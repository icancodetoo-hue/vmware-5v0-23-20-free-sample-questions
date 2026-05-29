# VMware vSphere with Tanzu Specialist (5V0-23.20) Free Sample Questions

Prepare for the **VMware vSphere with Tanzu Specialist** exam with these **free practice questions** covering key topics tested on the real exam.
*Need more? [Get the full question bank](https://mockingowl.com/exams/vmware/5v0-23-20/).*

## Sample Questions

### Question 1

Which process should be used to upgrade the vSphere with Tanzu Supervisor Cluster?

- A) Use the vSphere Client, navigate to Workload Management, and apply updates
- B) Use kubectl, and apply an update manifest specification to the Supervisor Cluster
- C) Use the vSphere Client, navigate to vSphere Lifecycle Manager, and apply updates
- D) Allow vSphere with Tanzu Supervisor Cluster to upgrade automatically when new versions are available

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Use the vSphere Client, navigate to Workload Management, and apply updates**
</details>

---

### Question 2

What needs to be deployed to access applications on vSphere with Tanzu?

- A) vSphere Distributed Switch
- B) Virtual router
- C) Internal load balancer
- D) External load balancer

<details>
<summary>Click to reveal answer</summary>

**Answer: D) External load balancer**
</details>

---

### Question 3

An administrator needs to assign access to a vSphere Namespace.

Which two valid roles may be assigned to a user or a group of users? (Choose two.)

- A) Create
- B) Modify
- C) Delete
- D) View
- E) Edit

<details>
<summary>Click to reveal answer</summary>

**Answer: D) View and E) Edit**
</details>

---

### Question 4

Which vSphere with Tanzu Workload Network topology provides Layer 2 isolation between Tanzu Kubernetes clusters across namespaces when vSphere Distributed Switches are used?

- A) dedicated Primary Workload Network for the Supervisor Cluster control plane VMs and separate Workload Networks for each namespace
- B) dedicated Primary Workload Network for the Supervisor Cluster control plane VMs and a single Workload Network for namespaces
- C) single Workload Network for the Supervisor Cluster control plane VMs and Tanzu Kubernetes clusters
- D) Distributed firewall rules to isolate namespaces

<details>
<summary>Click to reveal answer</summary>

**Answer: A) dedicated Primary Workload Network for the Supervisor Cluster control plane VMs and separate Workload Networks for each namespace**
</details>

---

### Question 5

How can you remove unreferenced container images from a project in an embedded Registry Service?

- A) Delete images in Content Library
- B) Use kubectl to delete the images
- C) Delete the namespace using the vSphere Client
- D) Purge a namespace using the vSphere Client

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Purge a namespace using the vSphere Client**
</details>

---

### Question 6

A user needs to identify the namespaces that may be accessed.
Which command will provide the desired output?

- A) kubectl get storageclasses
- B) kubectl config use-context
- C) kubectl config get-contexts
- D) kubectl get contexts

<details>
<summary>Click to reveal answer</summary>

**Answer: C) kubectl config get-contexts**
</details>

---

### Question 7

Which name is a valid namespace name?

- A) name$pace01
- B) namespace-01
- C) namespace_01
- D) NameSpace 01

<details>
<summary>Click to reveal answer</summary>

**Answer: B) namespace-01**
</details>

---

### Question 8

Which two items must be provided before a vSphere with Tanzu Supervisor Namespace can be created? (Choose two.)

- A) vSphere with Tanzu Enabled Cluster
- B) DNS-compliant Name
- C) Permissions
- D) Storage Policy
- E) Resource Limits

<details>
<summary>Click to reveal answer</summary>

**Answer: A) vSphere with Tanzu Enabled Cluster and D) Storage Policy**
</details>

---

### Question 9

An administrator is tasked with horizontally scaling an existing Tanzu Kubernetes cluster from 6 to 4 nodes.

Which action does the administrator need to complete to ensure the cluster scales successfully when updating the YAML definition?

- A) Decrease the number of control plane nodes to 4
- B) Decrease the number of worker nodes to 4
- C) Update the Virtual Machine Class Type
- D) Update the Kubernetes version to the latest supported version

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Decrease the number of worker nodes to 4**
</details>

---

### Question 10

What is the primary way that the Supervisor Cluster enables vSphere administrators to provide governance around DevOps on-demand workloads?

- A) Namespaces act as resource envelopes with policy that limits access and resource consumption
- B) Root access to ESXi hosts is disabled
- C) Load Balancer and multiple control plane nodes provide high availability
- D) Prometheus provides observability to the cluster

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Namespaces act as resource envelopes with policy that limits access and resource consumption**
</details>

---

### Question 11

When creating a Supervisor Namespace, which item must be added to ensure that the end user can consume the namespace?

- A) Content Library
- B) Permissions
- C) Storage
- D) Limits

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Permissions**
</details>

---

### Question 12

The Gold storage policy has been assigned to the Web namespace, and the DevOps engineer wants to place a persistent volume for the Web application in the Gold storage class.
How should this goal be accomplished?

- A) Indicate the Gold storage class in the persistent volume claim specification
- B) Assign the persistent volume to the Gold storage class
- C) Indicate the Gold storage class in the persistent volume specification
- D) Configure tag-based placement for the persistent volume

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Indicate the Gold storage class in the persistent volume claim specification**
</details>

---

### Question 13

Which statement accurately describes a vSphere with Tanzu Supervisor Cluster?

- A) It is a Kubernetes cluster deployed by developers using a YAML specification file
- B) It aggregates hosts across vSphere clusters to form a Kubernetes cluster on vSphere
- C) It enables vSphere High Availability and Distributed Resource Scheduler
- D) It exposes a Kubernetes API for use by DevOps teams

<details>
<summary>Click to reveal answer</summary>

**Answer: D) It exposes a Kubernetes API for use by DevOps teams**
</details>

---

### Question 14

What is required to enable Workload Management?

- A) vSphere Distributed Switch
- B) Windows Network Load Balancer
- C) Github repository
- D) NSX-V

<details>
<summary>Click to reveal answer</summary>

**Answer: A) vSphere Distributed Switch**
</details>

---

### Question 15

A development team has submitted a YAML specification to create a Tanzu Kubernetes cluster called dev-cluster and wants to verify that the cluster is running.

Which command should be run to obtain this verification?

- A) kubectl show tkc dev-cluster
- B) kubectl get cluster dev-cluster
- C) kubectl get tkc dev-cluster
- D) kubectl list cluster dev-cluster

<details>
<summary>Click to reveal answer</summary>

**Answer: C) kubectl get tkc dev-cluster**
</details>

---

### Question 16

Which open-source project extends the Docker registry source code to provide an enterprise-class registry server?

- A) Namespace
- B) Manifest
- C) Harbor
- D) Github

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Harbor**
</details>

---

### Question 17

To which set of networks are the Supervisor Cluster nodes attached when deploying with an NSX-T network topology?

- A) Frontend and Workload
- B) Frontend and Management
- C) Workload and NSX Overlay
- D) Management and NSX Overlay

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Management and NSX Overlay**
</details>

---

### Question 18

Which statement provides the most accurate description for the Sphere let?

- A) The Spherelet allows the ESXi host to become part of the Kubernetes cluster
- B) The Spherelet provides high availability for the Kubernetes cluster
- C) The Spherelets exist as VMs and are load balanced, each with their own IP address
- D) The Spherelet includes a paravirtualized Linux kernel that works together with the hypervisor

<details>
<summary>Click to reveal answer</summary>

**Answer: A) The Spherelet allows the ESXi host to become part of the Kubernetes cluster**
</details>

---

### Question 19

Which description accurately characterizes virtual machine class types for Tanzu Kubernetes cluster (TKC) nodes?

- A) best-effort class does not provide high availability for TKC nodes
- B) best-effort class reserves CPU and Memory resources for TKC nodes
- C) guaranteed class provides high availability for TKC nodes
- D) guaranteed class reserves CPU and Memory resources for TKC nodes

<details>
<summary>Click to reveal answer</summary>

**Answer: D) guaranteed class reserves CPU and Memory resources for TKC nodes**
</details>

---

### Question 20

Which value must be increased or decreased to horizontally scale a Tanzu Kubernetes cluster?

- A) Namespaces
- B) etcd instance
- C) Worker node count
- D) ReplicaSets

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Worker node count**
</details>

---

## Practice Simulation

Test yourself under real exam conditions with a timed practice test:

▶️ [**Launch 5V0-23.20 Practice Simulator**](https://mockingowl.com/exams/vmware/5v0-23-20/practice-test/)

## Full Question Bank

Ready to pass? Get the complete exam with hundreds of questions, detailed explanations, and performance tracking:

📦 [**Purchase Full 5V0-23.20 Exam**](https://mockingowl.com/exams/vmware/5v0-23-20/)

---

*5V0-23.20 practice test, vSphere with Tanzu, 5V0-23.20, Tanzu specialist, vSphere Tanzu exam*
