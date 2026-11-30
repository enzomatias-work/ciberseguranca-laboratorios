# Laboratórios de Cibersegurança

Relatórios dos projetos de laboratório que desenvolvi no CTeSP em Cibersegurança (ISTEC). Cada relatório descreve a implementação, as ferramentas usadas, a validação e os problemas encontrados e resolvidos.

## Relatórios

### 1. Infraestrutura de rede e SIEM
[Ver relatório](Firewall_OPNsense_DNS_e_DHCP_servidor_Web_monitoriza%C3%A7%C3%A3o_e_SIEM%20.pdf)

Rede empresarial para uma empresa fictícia de consultoria, com firewall, serviços de rede, monitorização e SIEM.

- **Firewall e gateway:** OPNsense com rede interna segmentada
- **DNS e DHCP:** Dnsmasq, com registos diretos e inversos e reservas por MAC
- **Servidores:** Ubuntu Server com IP fixo e SSH, e servidor web com WordPress, MariaDB e Redis
- **Monitorização:** Nagios, com verificações de PING, HTTP, SSH e disco, e SNMP na firewall
- **SIEM:** Wazuh com agentes nos servidores e alerta de integridade de ficheiros (FIM)

### 2. Active Directory e serviços de infraestrutura
[Ver relatório](Implementação_de_Active_Directory_e_Serviços_de_Infraestrutura.pdf)

Infraestrutura Windows Server para uma organização com escritório central e filiais.

- **Domínio:** Active Directory com dois controladores de domínio
- **Políticas:** GPOs para restrições e padronização do ambiente
- **Serviços:** DHCP em failover e servidor de ficheiros com quotas
- **Virtualização:** Hyper-V com replicação e Live Migration
- **Backups:** Windows Server Backup e Veeam

## Ferramentas

OPNsense, Dnsmasq, Nagios, Wazuh, Windows Server, Active Directory, Hyper-V, Veeam, Ubuntu Server, Apache, MariaDB

## Contacto

Enzo Matias, Lisboa 
