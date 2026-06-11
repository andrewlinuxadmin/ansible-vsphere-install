# VMware DR - Automação de Instalação e Configuração

Conjunto de roles Ansible para instalação automatizada do VMware ESXi, configuração de infraestrutura (datastore, rede, licença), deploy de VM DNS e vCenter Server.

## Ambiente Testado

| Componente | Versão |
|---|---|
| Control Node | Ubuntu 24.04 / RHEL 9 |
| Ansible Core | 2.14 |
| Python | 3.9 |
| Servidor alvo | Dell PowerEdge R830 (iDRAC 8 v2.86.86.86) |
| ESXi | VMware ESXi 8.0 U3 |
| vCenter | VMware vCenter Server 8.0.2 |

## Roles Disponíveis

| Role | Descrição | Método |
|---|---|---|
| `esxi_install` | Instalação unattended do ESXi via Redfish/iDRAC | API Redfish + NFS |
| `esxi_license` | Aplicar licença no ESXi | SSH |
| `esxi_datastore` | Criar datastore VMFS6 no disco local | API + SSH |
| `esxi_network` | Criar vSwitches (LAG/IP hash) e PortGroups | API |
| `esxi_vm_dns` | Criar VM RHEL 9 com DNS (bind) configurado | API + SSH |
| `vcenter_deploy` | Deploy do vCenter Server Appliance (VCSA) | CLI (vcsa-deploy) |
| `vcenter_add_hosts` | Adicionar hosts ESXi ao vCenter | API |

## Pré-requisitos

### Control Node

```bash
# Instalar dependências
sudo apt install -y xorriso sshpass    # Ubuntu
sudo dnf install -y xorriso sshpass    # RHEL 9

# Instalar módulos Python
pip3 install -r requirements.txt

# Instalar collections Ansible
ansible-galaxy collection install -r requirements.yml
```

### ISOs necessárias

| ISO | Uso |
|---|---|
| VMware ESXi Installer | Instalação do ESXi (servida via NFS ao iDRAC) |
| RHEL 9 DVD | Instalação da VM DNS |
| VMware VCSA | Deploy do vCenter Server |

### Conectividade

- **Control Node** → **iDRAC** (porta 443): instalação do ESXi
- **iDRAC** → **Servidor NFS**: montagem da ISO via Virtual Media
- **Control Node** → **ESXi** (porta 443 e SSH): configuração pós-instalação
- **Control Node** → **vCenter** (porta 443): licença e gestão

## Estrutura do Projeto

```
vmware-dr/
├── ansible.cfg
├── requirements.yml                # Collections Ansible
├── requirements.txt                # Módulos Python
├── README.md
│
├── esxi_full_example.yml           # Playbook completo (3 ESXi + DNS + vCenter)
├── esxi_install_example.yml        # Exemplo: instalação ESXi
├── esxi_config_example.yml         # Exemplo: configuração (licença + datastore + rede)
├── esxi_vm_dns_example.yml         # Exemplo: VM DNS
├── vcenter_deploy_example.yml      # Exemplo: deploy vCenter
├── esxi_vm_remove.yml              # Utilitário: remover VM
│
└── roles/
    ├── esxi_install/               # Instalação ESXi via Redfish
    │   ├── defaults/main.yml
    │   ├── templates/ks.cfg.j2
    │   └── tasks/
    ├── esxi_license/               # Licença ESXi via SSH
    │   ├── defaults/main.yml
    │   └── tasks/main.yml
    ├── esxi_datastore/             # Datastore VMFS6
    │   ├── defaults/main.yml
    │   └── tasks/main.yml
    ├── esxi_network/               # vSwitches + PortGroups via API
    │   ├── defaults/main.yml
    │   └── tasks/main.yml
    ├── esxi_vm_dns/                # VM RHEL 9 com DNS (bind)
    │   ├── defaults/main.yml
    │   ├── templates/ks_rhel9.cfg.j2
    │   └── tasks/
    ├── vcenter_deploy/             # Deploy vCenter (vcsa-deploy)
    │   ├── defaults/main.yml
    │   ├── templates/vcsa_deploy.json.j2
    │   └── tasks/main.yml
    └── vcenter_add_hosts/          # Adicionar ESXi ao vCenter
        ├── defaults/main.yml
        └── tasks/main.yml
```

## Uso Rápido

### Playbook completo (do zero até vCenter com hosts)

```bash
ansible-playbook esxi_full_example.yml
```

### Executar etapas individuais

```bash
ansible-playbook esxi_full_example.yml --tags install      # 1. Instalar ESXi
ansible-playbook esxi_full_example.yml --tags config       # 2. Licença + Datastore + Rede
ansible-playbook esxi_full_example.yml --tags dns          # 3. VM DNS
ansible-playbook esxi_full_example.yml --tags vcenter      # 4. Deploy vCenter
ansible-playbook esxi_full_example.yml --tags add_hosts    # 5. Adicionar hosts ao vCenter
```

### Configuração dos servidores

No playbook, defina a lista de servidores ESXi uma única vez. A mesma lista é usada para instalação, DNS e vCenter:

```yaml
vars:
  _esxi_servers:
    - name: "esxi01"
      ip: "192.168.1.51"
      bmc_host: "172.16.0.101"
    - name: "esxi02"
      ip: "192.168.1.52"
      bmc_host: "172.16.0.102"
    - name: "esxi03"
      ip: "192.168.1.53"
      bmc_host: "172.16.0.103"
```

Os campos `name` e `ip` são usados automaticamente por:
- **esxi_vm_dns** — registros DNS (A + PTR)
- **vcenter_add_hosts** — adicionar hosts ao vCenter

O campo `bmc_host` é usado apenas pela role `esxi_install`.

### Múltiplos servidores em paralelo (via shell)

```bash
ansible-playbook esxi_install_example.yml \
  -e esxi_bmc_host=172.16.0.101 \
  -e esxi_network_ip=192.168.1.51 \
  -e esxi_network_hostname=esxi01 &

ansible-playbook esxi_install_example.yml \
  -e esxi_bmc_host=172.16.0.102 \
  -e esxi_network_ip=192.168.1.52 \
  -e esxi_network_hostname=esxi02 &

wait
```

### Remover uma VM

```bash
ansible-playbook esxi_vm_remove.yml -e vm_name=dns-server
```

## Fluxo de Execução Completo

```
1.  Instalar ESXi via Redfish iDRAC (ISO customizada com kickstart)
2.  Aplicar licença ESXi (SSH)
3.  Criar datastore VMFS6 no disco local (API + SSH)
4.  Configurar vSwitches com LAG e PortGroups (API)
5.  Criar VM RHEL 9 com DNS (bind) configurado (API)
6.  Deploy vCenter Server Appliance (vcsa-deploy CLI)
7.  Adicionar hosts ESXi ao vCenter (API)
```

## Troubleshooting

| Problema | Causa | Solução |
|---|---|---|
| Virtual Media Insert falha | Jobs pendentes no iDRAC | `ssh root@<BMC> "racadm jobqueue delete --all"` |
| Boot loop pela ISO | BootOnce não funcionou | Verificar jobs de ImportConfiguration pendentes |
| CPU_SUPPORT_WARNING no boot | CPU antiga + ESXi 8.x | `esxi_allow_legacy_cpu: true` (default) |
| VMFS disk already in use | Disco com partições de sistema | Role usa SSH para criar partição no espaço livre |
| vsphere_copy BrokenPipe | Upload grande falha via API | Reiniciar hostd/rhttpproxy no ESXi |
| vCenter Connection reset | Firewall entre control node e vCenter | Liberar porta 443 entre as redes |
| vcenter_license falha | pyvmomi incompatível | Usar pyvmomi 8.0.3.x com community.vmware 4.x |
| Rede da VM não persiste | Kickstart RHEL 9 + nome de interface | Fixar `--device=ens160` no kickstart |
