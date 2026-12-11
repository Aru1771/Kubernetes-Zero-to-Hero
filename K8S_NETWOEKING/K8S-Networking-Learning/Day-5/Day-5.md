Day 5 — AWS VPC CNI and Pod IP Allocation
==========================================

Today we'll learn how an EKS Pod gets its IP address, 
how AWS network interfaces are involved, and why running out of IP addresses can prevent Pods from starting.

* How does an EKS Pod get an IP address?

      In a typical Amazon EKS cluster using the AWS VPC CNI, Pods receive IP addresses from your VPC network.
  
<img width="967" height="530" alt="image" src="https://github.com/user-attachments/assets/8522ad06-dd2a-43b1-91fb-121a72968e74" />

The flow is:

      1. Kubernetes schedules a Pod onto a worker node.
      2. The AWS VPC CNI configures the Pod's network.
      3. It allocates an available IP address and sets up the necessary networking.
      4. The Pod can use that IP to communicate, subject to routing and network security rules.

* The VPC CNI is responsible for networking setup and IP allocation; Kubernetes scheduling alone does not allocate the Pod's VPC IP.

What is an ENI, and why does it matter?

* An ENI (Elastic Network Interface) is a virtual network interface attached to an EC2 instance. It has a private IP address and can have additional private IP addresses.

In the standard AWS VPC CNI setup:

      The worker node has a primary network interface.
      The CNI can use additional IP addresses on network interfaces for Pods.
      The number of network interfaces and IP addresses available depends on the EC2 instance type and CNI configuration.

* For example, imagine your worker node has only a few available Pod IP addresses. If those addresses are exhausted and the CNI cannot obtain more, new Pods may fail to start.

* One important detail: AWS VPC CNI can also use prefix delegation, where it assigns a block of IP addresses rather than allocating only individual secondary IPs. We'll explore that later.

What happens when Pod IP addresses run out?

* Imagine you deploy five replicas of an application, but your worker nodes cannot allocate IP addresses for two of them.

You might see:

      - Some Pods running successfully.
      - Other Pods stuck in ContainerCreating.
      - Events or CNI logs showing IP allocation or network setup failures.

* The exact symptom can vary, so don't assume every ContainerCreating problem is IP exhaustion.

Practical lab — inspect your EKS networking:

* Run these read-only commands if you have access to an EKS cluster.

Step 1: Check Pod IP addresses

      kubectl get pods -A -o wide

* Look at the IP and NODE columns. These show the assigned Pod IP and the worker node hosting each Pod.

Step 2: Inspect worker node details

      kubectl get nodes -o wide
      kubectl describe node <node-name>

* Review the node's conditions, allocated resources, and events. These help distinguish IP/network setup problems from other scheduling issues.

Step 3: Check the AWS VPC CNI Pods

      kubectl get pods -n kube-system -o wide
Look for Pods named aws-node. The AWS VPC CNI runs as a DaemonSet, normally with an agent on each applicable worker node.

To inspect its logs:

      kubectl logs -n kube-system <aws-node-pod-name> -c aws-node --tail=100

* Look for messages mentioning IP allocation, IPAM, or network setup failures.

* If you don't currently have an EKS cluster, you can still learn the concepts now and practise the commands later. Avoid changing CNI settings during this lesson.




* When your EKS worker node boots up, it starts with one primary ENI and one primary private IP.
* To assign real VPC IP addresses to dozens of Kubernetes pods running on that single node, the AWS VPC CNI dynamically attaches additional secondary private IPs to that ENI, and if it runs out of space, it automatically allocates and attaches entirely new secondary ENIs to the EC2 instance.


The CNI Pre-allocates a "Warm Pool" of IPs
----------------------------------------------

The moment your worker node joins the cluster, the AWS VPC CNI DaemonSet communicates with the AWS EC2 API. It immediately allocates a "warm pool" of multiple secondary private IP addresses from your subnet and binds them to the node's primary ENI. When a new pod is scheduled, the CNI instantly assigns one of these pre-allocated secondary IPs directly to the pod's network namespace.




The Instance Type Limit (The Guardrail)
----------------------------------------

An ENI cannot hold an infinite number of IPs. Every EC2 instance type has strict hardware limits hardcoded by AWS.

• A small instance (like a t3.medium) can have a maximum of 3 ENIs, and each ENI can hold 6 private IPs (1 primary + 5 secondary). Max IPs = 18.
• A larger instance (like a m5.large) can have a maximum of 3 ENIs, and each ENI can hold 10 private IPs. Max IPs = 30.


<img width="818" height="590" alt="image" src="https://github.com/user-attachments/assets/60303c4c-2c53-4ce9-af92-72c1d235465e" />


Scaling out with Secondary ENIs
--------------------------------

When you deploy more pods than a single ENI can handle:
1. The AWS VPC CNI detects that the primary ENI is running out of secondary IPs.
2. The CNI automatically calls the AWS API to create a second ENI (Secondary ENI) and attaches it to your EC2 worker node.
3. It then allocates a brand new batch of secondary private IPs onto that second network card to feed the next wave of pods.



An Important Catch: Subnet Exhaustion
--------------------------------------

Because every single pod gets a real, dedicated IP address directly out of your VPC subnet range, EKS clusters can eat through subnet IPs very quickly. If your subnet is too small (e.g., a /24 with only 251 usable IPs), your worker nodes will fail to allocate secondary IPs, and your pods will get stuck in a ContainerCreating or Pending state.


Instance Type	vCPU	RAM (GiB)	Max ENIs	IPs per ENI	Max Pods Limit	Best Used For


m6i.xlarge	4	16	4	15	58	Production Baseline (Recommended)
m6i.2xlarge	8	32	4	30	118	High pod density
c6i.xlarge	4	8	4	15	58	Compute-heavy (CI/CD, APIs)
r6i.xlarge	4	32	4	15	58	Memory-heavy (Databases, Caching)



Step-by-Step: How Prefix Delegation + Warm Pool Act on Your ENI

1. Node Boots (Initial State):

      	• The node gets 1 Primary ENI (which has its own primary IP for the EC2 host itself).
      	• Because ENABLE_PREFIX_DELEGATION=true, it grabs Prefix #1 (16 IPs) to assign to your first pods.
      	• Because WARM_PREFIX_TARGET=1, it immediately grabs Prefix #2 (16 IPs) to sit empty in reserve as your warm pool.
      	• Result: Your Primary ENI now holds 32 pod IPs (16 ready to use + 16 warm reserve).
2. Pods Start Deploying (Pods 1 to 16):
   
      	• Pods 1 through 16 get IPs from Prefix #1 instantly (zero AWS API delay).
      	• The moment Pod #1 takes an IP from Prefix #1, Prefix #1 is no longer "completely free/warm."
      	• To maintain WARM_PREFIX_TARGET=1 (one completely unused /28 block), the CNI keeps Prefix #2 untouched in reserve.
3. Pod #17 Launches (Crossing the Threshold):
   
      	• Prefix #1 is now 100% full (16/16 IPs used).
      	• Pod #17 immediately grabs the first IP from Prefix #2 with zero delay because Prefix #2 was already warm.
      	• Because Prefix #2 now only has 15 free IPs left, you no longer have a full warm prefix. The CNI quietly calls the AWS API in the background and attaches Prefix #3 (16 new IPs) to the ENI so you always have 1 full /28 block waiting for future spikes.
4. Pods Scale Down (Reclaiming IPs):
   
      	• If pods are deleted and both Prefix #2 and Prefix #3 become completely empty, you now have 2 warm prefixes instead of WARM_PREFIX_TARGET=1.
      	• The CNI will automatically release Prefix #3 back to your VPC subnet so other nodes can use those 16 IPs.


WARM_IP_TARGET: Definition: Specifies the number of free IP addresses IPAMD should try to keep available for future pod assignments on each node.

      WARM_IP_TARGET: "5"--Meaning: Maintain 5 free IP addresses for upcoming pods.

MINIMUM_IP_TARGET: Definition: Specifies the minimum total number of IP addresses IPAMD should allocate for pod networking on a node, including addresses already assigned to pods.

            MINIMUM_IP_TARGET: "30" - Meaning: Allocate at least 30 IP addresses for pod networking on that node.

WARM_ENI_TARGET: Definition: Specifies the number of additional ENIs IPAMD should try to keep available for pod IP assignment.

            WARM_ENI_TARGET: "1" -Meaning: Keep one additional ENI available, with its available IP addresses.

This is the default behavior in the standard secondary-IP configuration. If you configure WARM_IP_TARGET, it takes precedence over WARM_ENI_TARGET.

<img width="990" height="678" alt="image" src="https://github.com/user-attachments/assets/a760c5e4-47b8-47d6-ba7c-84fc5fdf7bb7" />

<img width="896" height="307" alt="image" src="https://github.com/user-attachments/assets/210ee3db-675a-4463-b6a7-d09dc50099ea" />

<img width="987" height="746" alt="image" src="https://github.com/user-attachments/assets/64b25b84-4441-4a06-9f2c-fb2a4fa97872" />

<img width="793" height="780" alt="image" src="https://github.com/user-attachments/assets/98cf0dcb-31eb-45d3-bbec-ace8d7f00da3" />

You can also inspect the CNI logs:

      kubectl logs -n kube-system \
        -l k8s-app=aws-node \
        -c aws-node
