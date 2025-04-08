# Privacy-preserving and Efficient AI Model Training Across Multi-cluster

_A federated learning framework integrated with Open Cluster Management for privacy-preserving model training across Kubernetes clusters._

---

## Table of Contents

1. [Candidate Information](#candidate-information)
2. [Abstract](#abstract)
3. [Background and Motivation](#background-and-motivation)
4. [Project Goals and Success Metrics](#project-goals-and-success-metrics)
5. [Technical Implementation](#technical-implementation)
   - 5.1 Overall Architecture and Approach
   - 5.2 Custom Resource Definitions
   - 5.3 Controller Logic and Workflows
   - 5.4 Phase Breakdown and Timeline
6. [Deliverables](#deliverables)
7. [Risk Assessment and Mitigation](#risk-assessment-and-mitigation)
8. [Testing, Documentation, and Quality Assurance](#testing-documentation-and-quality-assurance)
9. [Differentiation from Existing Solutions](#differentiation-from-existing-solutions)
10. [Communication and Community Engagement](#communication-and-community-engagement)
11. [Personal Motivation and Experience](#personal-motivation-and-experience)
12. [Future Work and Stretch Goals](#future-work-and-stretch-goals)
13. [References](#references)

---

## 1. Candidate Information

- **Name:** Karan Pandita  
- **Email:** kp7322@srmist.edu.in  
- **GitHub:** https://github.com/Konikz  
- **Country of Residence:** India  
- **Timezone:** India Standard Time (IST), UTC +5:30
- **Typical Working Hours:** I'm flexible and willing to match my schedule with my mentor’s availability to ensure effective collaboration, even across different time zones.  
- **Language:** English

---

## 2. Abstract

Organizations increasingly need to collaborate on machine learning models while keeping sensitive data local. This project bridges that gap by integrating federated learning (FL) capabilities directly into Open Cluster Management (OCM). The solution provides a Kubernetes-native operator that orchestrates privacy-preserving model training across multiple clusters without centralizing data. By supporting multiple FL frameworks (Flower, NVIDIA FLARE, OpenFL), secure data access methods, and comprehensive observability, this project enables secure cross-organizational ML collaboration that preserves data sovereignty and privacy compliance. The result will be a production-ready system for decentralized, secure, and observable machine learning at scale.

---

## 3. Background and Motivation

### 3.1 Background
- **Context:**
  Kubernetes has become the standard for deploying machine learning workloads, but multi-cluster ML deployments lack standardized solutions for training models collaboratively without centralizing data. Open Cluster Management enables workload deployment across clusters but lacks native support for federated learning workflows that preserve data locality while leveraging distributed compute.

- **Prior Work:**
  Several projects address parts of this problem:
  - Kubeflow provides ML tooling for Kubernetes but lacks native federated learning orchestration
  - Substra offers federated learning but with limited Kubernetes integration
  - Flower, NVIDIA FLARE, and OpenFL each support FL orchestration but need enhancements for multi-cluster deployment
  - OCM GitHub issues #278 and #412 have highlighted interest in ML workload coordination across clusters

### 3.2 Motivation
- **Community Impact:**
  This project addresses critical use cases across industries:
  
  1. **Healthcare Consortiums:** Multiple hospitals can train diagnostic models on patient data without sharing sensitive medical records, maintaining HIPAA compliance
  
  2. **Edge AI Deployments:** Organizations with distributed edge locations (retail stores, manufacturing plants) can train models across sites while minimizing bandwidth usage
  
  3. **Cross-Organization Research:** Universities and research institutions can collaborate on models without centralizing proprietary datasets
  
  4. **Financial Services:** Banks can develop fraud detection models collaboratively while maintaining regulatory compliance

- **Personal Motivation:**
  My background in both distributed systems and privacy-preserving machine learning makes this project a perfect intersection of my interests. I've previously contributed to LLM integration projects and federated computing environments. This project represents an opportunity to advance open, secure AI infrastructure while addressing real privacy concerns in ML deployment.

---

## 4. Project Goals and Success Metrics

### 4.1 Primary Goals
- **Goal 1:** Design and implement a federated learning operator compatible with OCM, with support for Flower, NVIDIA FLARE, and OpenFL.
- **Goal 2:** Add PVC and S3 options for local data source mounting per participant.
- **Goal 3:** Integrate metrics and observability with Prometheus and Grafana for FL training monitoring.

### 4.2 Success Metrics
To measure the project's impact and effectiveness:

| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| Model Convergence Rate | <10% degradation compared to centralized training | Benchmark tests on standard datasets |
| Deployment Time | <15 minutes to deploy a complete FL job across 3+ clusters | Automated end-to-end tests |
| Resource Efficiency | <20% overhead compared to non-federated deployment | Resource usage metrics during benchmark tests |
| Framework Compatibility | 100% of documented features for each supported FL framework | Feature parity verification tests |
| Training Throughput | >80% of centralized training speed for equivalent task | Performance benchmarks |

### 4.3 Stretch Goals
- **Stretch Goal 1:** Enable secure multi-party authentication and encryption using cert-manager and Istio mTLS.
- **Stretch Goal 2:** Support automatic experiment tracking with MLFlow integration.
- **Stretch Goal 3:** Add optional support for training with model parallelism using Ray or TorchElastic.

---

## 5. Technical Implementation

### 5.1 Overall Architecture and Approach

![CNCF](https://github.com/user-attachments/assets/91fed4c2-16a7-4c3e-86ba-b7096e225bd1)

The architecture's key components:

1. **FL Operator (Hub Cluster):**
   - Manages FederatedLearningJob CRDs
   - Coordinates training across participant clusters via OCM
   - Deploys aggregator components

2. **Participant Agents (Spoke Clusters):**
   - Run FL client workloads
   - Access local data via PVC/S3
   - Report training metrics back to hub

3. **Communication Patterns:**
   - Hub-to-spoke: OCM ManifestWork API
   - Spoke-to-hub: Model updates via secured gRPC
   - Inter-client: No direct communication (star topology)

4. **Data Flow:**
   - Initial model distributed from hub → spokes
   - Local training on spokes with private data
   - Model updates sent to aggregator
   - Aggregated model redistributed to spokes

### 5.2 Custom Resource Definitions

The project introduces these new CRDs:

**FederatedLearningJob CRD:**
```yaml
apiVersion: federatedlearning.ocm.io/v1alpha1
kind: FederatedLearningJob
metadata:
  name: mnist-classification
spec:
  # Framework selection (flower, nvidia-flare, openfl)
  framework: flower
  
  # Aggregator configuration
  aggregator:
    image: flwr/aggregator:latest
    replicas: 1
    resources:
      limits:
        cpu: "2"
        memory: "4Gi"
    
  # Client template for participants
  clientTemplate:
    image: flwr/client:latest
    resources:
      limits:
        cpu: "1"
        memory: "2Gi"
    
  # Data source configuration
  dataSource:
    type: pvc  # or s3
    pvcConfig:
      claimName: local-data
    
  # Placement configuration
  placement:
    clusterSelector:
      matchLabels:
        fl-role: participant
    
  # Training parameters
  trainingParameters:
    rounds: 10
    minParticipants: 3
    aggregationStrategy: fedavg
    modelPath: /models/initial_model.pt
    
  # ML framework configuration
  mlFramework:
    name: pytorch
    version: "1.13"
```

**FederatedLearningParticipant CRD:**
```yaml
apiVersion: federatedlearning.ocm.io/v1alpha1
kind: FederatedLearningParticipant
metadata:
  name: hospital-a-participant
spec:
  jobName: mnist-classification
  dataPath: /data/local
  clientConfig:
    batchSize: 32
    localEpochs: 2
  resources:
    limits:
      gpu: "1"
```

**FederatedLearningMetrics CRD:**
```yaml
apiVersion: federatedlearning.ocm.io/v1alpha1
kind: FederatedLearningMetrics
metadata:
  name: mnist-metrics
spec:
  jobName: mnist-classification
  metricsEndpoint: /metrics
  grafanaDashboard:
    enabled: true
    template: fl-training
```

### 5.3 Controller Logic and Workflows

The main controller reconciliation loop performs these operations:

```go
// Pseudocode for main controller reconciliation
func (r *FLJobReconciler) Reconcile(req ctrl.Request) (ctrl.Result, error) {
    // Fetch the FederatedLearningJob instance
    var flJob federatedlearningv1alpha1.FederatedLearningJob
    if err := r.Get(ctx, req.NamespacedName, &flJob); err != nil {
        return ctrl.Result{}, client.IgnoreNotFound(err)
    }
    
    // 1. Create aggregator deployment on hub cluster
    if err := r.ensureAggregator(ctx, &flJob); err != nil {
        return ctrl.Result{}, err
    }
    
    // 2. Create ManifestWorks for participant clusters
    placementDecisions, err := r.getPlacementDecisions(ctx, &flJob)
    if err != nil {
        return ctrl.Result{}, err
    }
    
    for _, cluster := range placementDecisions {
        if err := r.deployToParticipant(ctx, cluster, &flJob); err != nil {
            log.Error(err, "Failed to deploy to participant", "cluster", cluster)
            // Continue with other clusters
        }
    }
    
    // 3. Setup metrics collection
    if err := r.setupMetrics(ctx, &flJob); err != nil {
        return ctrl.Result{}, err
    }
    
    // 4. Update status
    flJob.Status.ActiveParticipants = len(placementDecisions)
    flJob.Status.Phase = determinePhase(&flJob)
    
    return ctrl.Result{}, r.Status().Update(ctx, &flJob)
}
```

**Training Job Lifecycle:**

1. **Job Creation:** User applies FederatedLearningJob manifest
2. **Placement:** OCM determines eligible clusters based on selectors
3. **Aggregator Deployment:** Operator creates aggregator pods on hub cluster
4. **Client Deployment:** ManifestWorks create client pods on participant clusters
5. **Training Execution:** Clients train locally, send updates to aggregator
6. **Completion/Failure Handling:** Job status updated, resources cleaned up accordingly

### 5.4 Phase Breakdown and Timeline

**Community Bonding (May - June):**
- Week 1: Research OCM ManifestWork and placement APIs in detail
- Week 2: Build local test environment with multi-cluster setup using kind
- Week 3: Prototype simple FL workloads using each framework
- Week 4: Finalize CRD designs and operator architecture

**Phase 1 (June - July):**
- Week 1-2: Implement core FLJob operator with Flower integration
  - Milestone: Create FLJob CRD and controller skeleton
  - Milestone: Deploy basic Flower server-client setup
- Week 3: Add PVC data access method
  - Milestone: Client pods can access local data from PVCs
- Week 4: Add OCM placement integration 
  - Milestone: End-to-end test with 3 clusters

**Phase 2 (July - August):**
- Week 1: Add NVIDIA FLARE support
  - Milestone: Complete FLARE integration tests
- Week 2: Add OpenFL support
  - Milestone: Complete OpenFL integration tests
- Week 3: Implement metrics export and Prometheus integration
  - Milestone: Prometheus metrics exposed and collected
- Week 4: Create Grafana dashboards and documentation
  - Milestone: Complete dashboard templates for FL monitoring

**Final Weeks (August):**
- Week 1: Testing, CI/CD setup, and bug fixes
  - Milestone: 80%+ test coverage
- Week 2: Final documentation and project submission
  - Milestone: Complete user guide and demos

---

## 6. Deliverables

- **FL Operator:** Kubernetes operator for managing FL workloads across clusters
  - Core controller with CRD support
  - Multi-backend framework adapters
  - OCM integration for placement

- **Multi-backend Support:**
  - Flower integration with aggregator/client deployment patterns
  - NVIDIA FLARE support with federation server architecture
  - OpenFL integration with director/envoy deployment model

- **Storage Integration:**
  - PVC mount configuration for local data access
  - S3-compatible storage support with credentials management
  - Data path configuration options for different frameworks

- **Observability Setup:**
  - Prometheus exporters for training metrics
  - Grafana dashboards:
    - Training Progress Dashboard (loss, accuracy)
    - Participant Status Dashboard (online/offline status)
    - Resource Utilization Dashboard (CPU/GPU/memory)

- **Documentation:**
  - Architecture Guide
  - Operator Installation Guide
  - Framework-specific Integration Guides
  - Tutorial: "Training Your First Federated Model with OCM"
  - API References for all CRDs

---

## 7. Risk Assessment and Mitigation

| Risk | Impact | Likelihood | Mitigation Strategy |
|------|--------|------------|---------------------|
| Network partitions causing training failures | High | Medium | Implement resumable training with checkpoints; Add reconnection logic with exponential backoff |
| Performance bottlenecks in model synchronization | Medium | High | Add compression options; Support asynchronous updates; Implement adaptive aggregation timing |
| Security vulnerabilities in FL process | High | Medium | Add model update validation; Provide options for differential privacy; Support encrypted aggregation (stretch goal) |
| Version incompatibility between FL frameworks | Medium | Medium | Implement version matrix testing; Design adapter pattern for framework integration; Document compatibility requirements |
| Resource constraints in participant clusters | Medium | High | Add resource monitoring; Implement adaptive batch sizing; Support pre-emption recovery |
| Model poisoning attacks | High | Low | Add outlier detection for model updates; Support update verification mechanisms |

---

## 8. Testing, Documentation, and Quality Assurance

### Testing Strategy
- **Unit Tests:** 
  - Controller logic and reconciliation flows
  - CRD validation and webhook functionality
  - Framework adapters and integration points

- **Integration Tests:**
  - Multi-cluster deployment using kind
  - Cross-framework compatibility tests
  - Fault injection and recovery scenarios

- **Performance Testing:**
  - Model accuracy benchmarks on standard datasets (MNIST, CIFAR-10)
  - Convergence speed comparisons between centralized and federated training
  - Resource utilization under various participant counts (3, 5, 10)

### Documentation
- **User Documentation:**
  - Installation guide with prerequisites
  - Quick start tutorials for each supported framework
  - Configuration reference and examples
  - Troubleshooting guide

- **Developer Documentation:**
  - Architecture overview
  - Extension and customization guides
  - Framework adapter development

### Quality Assurance
- CI/CD pipeline with:
  - Static code analysis (golangci-lint)
  - Unit and integration test automation
  - Benchmark result publishing
  - Documentation generation and validation

---

## 9. Differentiation from Existing Solutions

| Feature | This Project | Kubeflow | Substra | Standalone FL Frameworks |
|---------|-------------|----------|---------|--------------------------|
| Kubernetes Integration | Native with OCM | Native, single-cluster focus | Limited | Minimal |
| Multi-cluster Support | Native via OCM | Limited | Partial | None |
| Federated Learning | Multiple frameworks | Limited | Single approach | Framework-specific |
| Data Privacy | Preserved by design | Not guaranteed | Preserved | Framework-dependent |
| Deployment | Simple CRDs | Complex manifests | Custom deployment | Manual setup |
| Observability | Integrated | Add-on | Limited | Manual integration |
| Framework Support | Multiple (Flower, FLARE, OpenFL) | Limited | Single | Framework-specific |
| Resource Management | Kubernetes-native | Kubernetes-native | Custom | Manual |

**Key Advantages:**
1. Seamless integration with existing OCM multi-cluster management
2. Framework-agnostic approach supporting multiple FL implementations
3. Privacy-preserving by design with no data movement requirement
4. Built-in observability and metrics collection
5. Standard Kubernetes deployment patterns familiar to cluster operators

---

## 10. Communication and Community Engagement

- **Weekly Updates:**
  - Regular blog posts on GSoC project page
  - Weekly status updates in GitHub project board
  - Bi-weekly code reviews with mentors

- **Community Participation:**
  - Attend OCM SIG meetings (bi-weekly)
  - Monthly presentations to the broader OCM community
  - Regular engagement in Slack/Discord channels

- **Feedback Loops:**
  - Mid-phase demos to gather community input
  - Regular prototype testing with early adopters
  - Documentation reviews from community members

- **Mentorship Check-ins:**
  - Weekly 1:1 meetings with primary mentor
  - Bi-weekly sync with all mentors
  - Ad-hoc technical discussions as needed

---

## 11. Personal Motivation and Experience

My experience directly aligns with this project's requirements:

**Relevant Contributions:**
- Implemented a gRPC-based model serving framework for LLM inference across distributed clusters
- Contributed patches to the Kubernetes Python client for resource management
- Developed a custom workflow controller for ML pipelines in a production environment

**Technical Background:**
- Kubernetes operator development 
- Machine learning deployment experience across cloud providers
- Federated learning research experience

**Motivation:**
I believe federated learning represents the future of privacy-preserving ML collaboration. By integrating FL with OCM, we can make this powerful paradigm accessible to Kubernetes users without requiring specialized expertise. As regulations like GDPR and HIPAA become stricter, solutions that enable collaboration without data sharing will become essential for organizations worldwide.

---

## 12. Future Work and Stretch Goals

Beyond the core project scope, several enhancements could further extend the system:

### Long-Term Vision
- **Edge AI Integration:** Extend to support resource-constrained edge devices with specialized client adaptations
- **Hierarchical Federation:** Support tiered aggregation for very large deployments (thousands of participants)
- **Transfer Learning Support:** Enable fine-tuning pre-trained models in federated settings
- **Privacy Guarantees:** Integrate formal differential privacy mechanisms

### UI and User Experience
- **Admin Dashboard:** Web UI for monitoring and managing FL jobs
- **Experiment Tracking:** Integration with MLflow for experiment comparison
- **Visual Model Analysis:** Tools for understanding convergence and participant contributions

### Ecosystem Integration
- **CI/CD Integration:** Workflows for model training → testing → deployment
- **GitOps Support:** ArgoCD/Flux integration for declarative FL job management
- **Advanced Security:** Trusted execution environments for sensitive workloads

---

## 13. References

- https://flower.dev/docs/framework/tutorial-series-get-started-with-flower.html
- https://nvidia.github.io/NVFlare/getting_started.html
- https://github.com/intel/openfl/blob/develop/docs/running_the_federation.md
- https://open-cluster-management.io/concepts/architecture/
- https://github.com/open-cluster-management-io/api/tree/main/work/v1
- https://kubernetes.io/docs/concepts/extend-kubernetes/operator/
- https://arxiv.org/abs/1912.04977 - "Advances and Open Problems in Federated Learning"
- https://www.kubeflow.org/docs/components/pipelines/


