**Objetivo**
-------------

- Faz o restart dos pods a partir de um evento/alerta, também aciona os responsáveis em caso de falha ou restart muito frequente.

=======================================================================

**Ambiente**
-------------

- Desenvolvimento
- Homologação
- Produção

=======================================================================

**Proprietário**
-------------

- Squad Infra DevOps
- Squad Automação

=======================================================================

**Funções**
-------------

- [x] Realiza o login no cluster K8S;
- [x] Faz o restart do pod com erro/falha;
- [x] Aciona os responsáveis em caso de reincidências de restart;
- [x] Aciona os responsáveis em caso de falha no restart;
- [x] Monitora o tempo de vida do pod.

=======================================================================

**Inventário**
-------------

- Link com as credenciais e urls usadas para logon no AKS
- https://aap-controller1.example.local/#/credentials?credential.name__icontains=Credencial&credential.name__icontains=AKS

- Para acesso são usados os Executions Nodes abaixo:
- [x] execnode1.example.local - 10.0.0.111 --------- Azure
- [x] execnode2.example.local - 10.0.0.112 -------- Azure
- [x] execnode3.example.local - 10.0.0.113 -------- Azure

=======================================================================

**Segurança**
-------------

Este projeto pertence à XP Corretora/XP Inc., mesma empresa já identificada em `tech-aap-cac` (que já continha, em `old/restart_pod/`, uma cópia mais antiga/desatualizada desta mesma automação). Migrado com os mesmos cuidados de segurança já aprovados para esse caso. Foram encontrados e corrigidos:

- Nomes reais de três funcionários (proprietários do projeto), removidos do README original.
- A URL real do Controller/AAP (`aac.xpcorretora.com.br`) e os hostnames e IPs privados reais de três execution nodes, genericizados.
