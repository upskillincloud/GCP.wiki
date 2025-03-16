https://youtu.be/oNioR_IRGAg

![image](https://github.com/user-attachments/assets/26d2856a-f2b6-4610-852d-299980e3bb61)

![image](https://github.com/user-attachments/assets/66cf2354-45c0-4fbe-9ea7-2b4fe8f5cbe9)

![image](https://github.com/user-attachments/assets/d0c1545f-26ed-4bd8-875c-9f1f4476a31e)

![image](https://github.com/user-attachments/assets/c83d61aa-34ab-4750-87cd-00efacfdf3c3)

![image](https://github.com/user-attachments/assets/1ab06f48-09a8-46d5-b4ca-c9f98399763c)

![image](https://github.com/user-attachments/assets/c8b00590-4168-471e-a990-95c76f21e4ed)

![image](https://github.com/user-attachments/assets/aada6457-d084-43b2-ad12-7cccfbc24a3a)

Nodes are computes or VM having Pods
![image](https://github.com/user-attachments/assets/998f95fd-88a3-405d-8ef3-189d61e94a6b)

![image](https://github.com/user-attachments/assets/629723f3-7bb0-46bf-8919-5a1714aa0b51)

## KUBECTL
![image](https://github.com/user-attachments/assets/22234437-05bc-4649-b977-a135cf0ec760)

## etcd
![image](https://github.com/user-attachments/assets/6228de1a-9913-4cdd-a7e3-650792780b55)

## kube-scheduler
![image](https://github.com/user-attachments/assets/4f4591bf-0f44-4193-af81-0c8f334dbb07)

![image](https://github.com/user-attachments/assets/bdf761e8-9586-4aa8-ba57-043a345a4712)

![image](https://github.com/user-attachments/assets/9ddf4880-f217-4f25-bd12-1004897cd646)

![image](https://github.com/user-attachments/assets/882bb30e-8d32-4ed7-8814-60736c52f6dc)

![image](https://github.com/user-attachments/assets/352046a4-62da-43f4-bf47-3e2802558f86)

![image](https://github.com/user-attachments/assets/ae302bc2-d688-44ae-813a-f3178c434021)

# We can think kublet as an agent in each node.
![image](https://github.com/user-attachments/assets/e2f82d4c-9c9c-4061-b5cd-df49a364fd38)

## Controler uses kublet to start the nodes and mage its lifecycle

![image](https://github.com/user-attachments/assets/1140a640-e937-4b83-b567-8c35854cd7bb)

## Container run time is the software used to launch a container from a container image

Kubernetes has several container runtime choices, but the linux component of it uses *containerd* the runtime component of Docker.

![image](https://github.com/user-attachments/assets/ab4f3d6f-9a04-4004-b197-b028b58cd823)

## kubeproxy component
![image](https://github.com/user-attachments/assets/7e334711-5957-49d5-8f44-08bc78262586)

![image](https://github.com/user-attachments/assets/af31978f-ec09-4f8e-bc79-8d0272286ac0)

## start here ##
And finally, there is the kube-proxy component, which maintains network connectivity among the Pods in a cluster.

In open source Kubernetes, network connectivity is accomplished by using the firewalling capabilities of iptables, which are built into the Linux kernel.

We saw that the Kubernetes Control Plane is a complex management system.

But how is GKE different from Kubernetes?

From the user’s perspective, it’s a lot simpler.

GKE manages all the control plane components for us.

It still exposes an IP address to which we send all of our Kubernetes API

requests, but GKE is responsible for provisioning and managing all the control plane infrastructure behind it.

It also eliminates the need for a separate control plane.

Node configuration and management depends on the type of GKE mode you use.

With the Autopilot mode, which is recommended, GKE manages the underlying infrastructure such as node configuration, auto scaling, auto-upgrades, baseline security configurations, and baseline networking configuration.

With the Standard mode, you manage the underlying infrastructure, including configuring the individual nodes.
## End here

![image](https://github.com/user-attachments/assets/9db9c1b7-f86c-4b5c-ac92-cfdc633eadc2)



![image](https://github.com/user-attachments/assets/4854a5cc-7f6f-4c40-a7fe-7fd263cd0af0)

Node Management
![image](https://github.com/user-attachments/assets/dc763d66-6b67-4886-b5ef-f75524a1794c)


![image](https://github.com/user-attachments/assets/c15596ff-3aa9-4ed2-828d-c9439dc538a3)



![image](https://github.com/user-attachments/assets/bc99f14c-597b-4446-8efa-3252e673c0d8)

![image](https://github.com/user-attachments/assets/1b2af5aa-67c7-48d6-a57c-7a0a734e9245)

![image](https://github.com/user-attachments/assets/b5ba273e-de8b-4b41-bb79-09b4b2a1d8ea)

![image](https://github.com/user-attachments/assets/023f4df4-7205-4708-ae54-f0820eb438c8)

![image](https://github.com/user-attachments/assets/3b0458fb-453f-4779-a3a6-d73439d32fa4)

![image](https://github.com/user-attachments/assets/171186b2-b6bb-4592-bb63-775e43a7d9ba)

![image](https://github.com/user-attachments/assets/3e075759-1a22-44ca-ac3b-b8b61df4cc75)

## Manifest file
This manifest file defines a desired state for a Pod: its name and a specific container image for it to run.

Required fields include: apiVersion, which states the Kubernetes API version used to create the object, kind, which states the object

you want (in this case, a Pod), and metadata, which identifies the object name, unique ID, and an optional namespace.

If several objects are related, it’s a best practice to define them all in the same YAML file.

## some screenshot
![image](https://github.com/user-attachments/assets/fa5b8687-bdfd-439a-8482-20c93af4675a)

## Version control is important and *Cloud source repositories* should be used
We strongly recommend saving YAML files in version-control repositories so it’s easier to track and manage changes and to undo those changes when necessary.

It’s also helpful when recreating or restoring a cluster.

Cloud Source Repositories is a popular service for this purpose.

https://youtu.be/Z7l9l1tNfN0

![image](https://github.com/user-attachments/assets/d4e41553-60fd-4790-b015-0bf1a8a4a25d)

![image](https://github.com/user-attachments/assets/24fa9a9e-72d4-49ab-a992-a9b92be424b9)

![image](https://github.com/user-attachments/assets/f997461f-0694-4f43-a250-71ba56c57f7e)


![image](https://github.com/user-attachments/assets/c5d5abb6-73c1-40d4-96a5-badd295fa756)

![image](https://github.com/user-attachments/assets/69d3622b-f549-4483-bafa-f56f51d944ed)


![image](https://github.com/user-attachments/assets/e4298184-5a16-4218-896f-c0b6554f461e)

![image](https://github.com/user-attachments/assets/462b6bf2-4b10-4e6c-b5fd-7d1e964667d3)

![image](https://github.com/user-attachments/assets/29d0d955-fb5e-4245-ba40-c4b244f1e180)

![image](https://github.com/user-attachments/assets/4f14ac10-441a-4252-9f97-06d9c799f84c)


Launch three replica of same container

![image](https://github.com/user-attachments/assets/84112e14-bcb0-437c-82cd-5cfbc1c8af04)


![image](https://github.com/user-attachments/assets/dcf0ceef-8a6d-4a62-a4e8-ee4cfa56e440)



