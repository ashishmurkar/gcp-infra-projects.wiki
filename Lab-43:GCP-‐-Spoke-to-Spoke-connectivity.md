# NVA setup in hub VM

**we nned to click on enable ip forwarding while creating the VM in hub**

**enable ip forwarding through VM server**

## screenshots

<img width="823" height="656" alt="image" src="https://github.com/user-attachments/assets/c097faa3-847b-4760-9d21-6723f87d254f" />

<img width="832" height="672" alt="image" src="https://github.com/user-attachments/assets/a92211d5-ab94-4b68-9f2a-adfe61b2938b" />

<img width="780" height="663" alt="image" src="https://github.com/user-attachments/assets/e6eeb8f1-6489-4f07-bf87-0308af8db678" />

<img width="1475" height="881" alt="image" src="https://github.com/user-attachments/assets/b088613c-957b-469f-939a-072ea488017a" />

<img width="819" height="460" alt="image" src="https://github.com/user-attachments/assets/85100447-58c2-43f3-978a-746e025f6717" />

## custom route creation

**custom route in flip-vpc**

<img width="1942" height="781" alt="image" src="https://github.com/user-attachments/assets/06db6248-8d37-4a5a-966e-490bd424707a" />

<img width="976" height="900" alt="image" src="https://github.com/user-attachments/assets/3a125cb5-4d7d-4b7c-bbcf-ded5a7a882f2" />

## above steps need to ignored in gcp spoke to spoke network setup, steps to setup spoke to spoke connectivity are given below:

**create vpc networks in hub compartment for hub and both the spoke**

<img width="1910" height="873" alt="image" src="https://github.com/user-attachments/assets/20e0ba7a-b40c-4f1a-9e9f-da652f040f90" />

**attach the VPC's to the hub computestorage and spoke projects throgh shared vpc**

<img width="1736" height="924" alt="image" src="https://github.com/user-attachments/assets/b6aa53bf-6e96-47f1-bd1f-f7a3c7c477e1" />

**create NVA IN hub computeandstorage project using 4 nic and attach the subnets of hub and spokes**

<img width="1212" height="829" alt="image" src="https://github.com/user-attachments/assets/8f1db672-9869-4b27-826f-387c6739ad6f" />

<img width="1913" height="790" alt="image" src="https://github.com/user-attachments/assets/33e85a00-ea43-4dc1-bb4b-3f3d0022a3ce" />

<img width="1918" height="842" alt="image" src="https://github.com/user-attachments/assets/c9cddc5d-4d80-49fa-a73c-cadfc4c39c6d" />

**route creation for spoke to spoke connectivity**

<img width="1210" height="830" alt="image" src="https://github.com/user-attachments/assets/8722dbc6-1da6-4583-ac8f-4628642d69fb" />

<img width="1918" height="843" alt="image" src="https://github.com/user-attachments/assets/cf584eee-7144-43d1-8269-f82cc00517c6" />

**firewall creation**

<img width="1742" height="782" alt="image" src="https://github.com/user-attachments/assets/39020542-f1b5-4c1c-a72f-4e24994393cb" />

**connectivity test**
<img width="1386" height="455" alt="image" src="https://github.com/user-attachments/assets/406dc553-a3bb-41ce-9b96-85c03503bbb9" />

