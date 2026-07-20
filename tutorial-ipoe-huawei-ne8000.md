# Tutorial: Configuração de IPoE no Huawei NE8000

## Sobre este tutorial

Este guia mostra, passo a passo, como configurar acesso banda larga via **IPoE (IP over Ethernet)** em um roteador **Huawei NE8000** atuando como **BRAS**, cobrindo desde a configuração do RADIUS até VLANs e interfaces de acesso.

> **Importante:** a sintaxe de comandos VRP para funções de BRAS pode variar ligeiramente conforme a versão de software (V800Rxx) e o modelo exato da família NE8000 (ex.: NE8000 M14/M8, F1A). Trate os comandos abaixo como um **modelo de referência consolidado**, e confirme detalhes finos (nomes de parâmetros, licenças exigidas) na *Configuration Guide – User Access* da sua versão específica antes de aplicar em produção.

---

## 1. Topologia de referência

```
[Assinantes] --(VLAN por cliente ou pool de VLANs)--> [Switch de acesso] --> [NE8000 - BRAS]
                                                                                   |
                                                                          [Servidor RADIUS]
```

- O NE8000 recebe o tráfego IPoE (DHCP) tagueado em VLAN(s) de um switch de agregação.
- A autenticação/autorização/tarifação (AAA) é delegada a um servidor RADIUS externo.
- O IP do assinante pode vir de um **pool local no NE8000** (mais comum em IPoE/DHCP) ou de um servidor DHCP externo via relay.

---

## 2. Pré-requisitos

1. Licença de **acesso BRAS** ativa no chassi/placa.
2. Ativar a função de acesso BRAS nas portas físicas que serão usadas (em algumas versões isso é feito via `license`/`active port-bras`):

```
system-view
license
 active port-bras slot 1 card 0 port 0-23
commit
```

3. Conectividade IP entre o NE8000 e o servidor RADIUS (rota, interface de gerência ou interface de negócio).

---

## 3. Configuração do RADIUS

### 3.1 Criar o template RADIUS

```
system-view
radius-server template RADIUS_IPOE
 radius-server authentication 10.10.10.10 1812 weight 80
 radius-server accounting 10.10.10.10 1813 weight 80
 radius-server shared-key cipher SenhaCompartilhada123
 radius-server retransmit 3
 radius-server timeout 5
 radius-server user-name domain-included
commit
```

- `radius-server authentication` / `accounting`: IP e porta do servidor RADIUS.
- `radius-server shared-key`: segredo compartilhado (deve ser idêntico ao configurado no servidor RADIUS).
- `user-name domain-included`: define se o nome de usuário enviado ao RADIUS inclui o domínio (ex.: `usuario@dominio`) — ajuste conforme o padrão exigido pelo seu RADIUS.

### 3.2 (Opcional) Habilitar atributos VLAN/NAS nos pacotes RADIUS

```
radius-server template RADIUS_IPOE
 radius-attribute nas-ip 172.16.0.1
 radius-attribute nas-port-id format ...
commit
```

> Ajuste os atributos NAS-IP-Address / NAS-Port-Id conforme o padrão exigido pela sua plataforma de RADIUS (muito usado por operadoras para identificar a origem do usuário: slot/porta/VLAN).

---

## 4. Configuração do esquema AAA

### 4.1 Esquema de autenticação

```
system-view
aaa
 authentication-scheme AUTH_IPOE
  authentication-mode radius
 quit
```

### 4.2 Esquema de tarifação (accounting)

```
 accounting-scheme ACCT_IPOE
  accounting-mode radius
  accounting realtime 5
 quit
```

- `accounting realtime 5`: envia contabilização intermediária a cada 5 minutos (ajustável conforme política).

### 4.3 Esquema de autorização (opcional, se usar autorização separada)

```
 authorization-scheme AUTHOR_IPOE
  authorization-mode radius
 quit
```

---

## 5. Configuração do domínio (domain) — amarrando AAA + RADIUS

```
aaa
 domain IPOE.COM
  authentication-scheme AUTH_IPOE
  accounting-scheme ACCT_IPOE
  authorization-scheme AUTHOR_IPOE
  radius-server RADIUS_IPOE
  ip-pool POOL_IPOE
 quit
quit
```

- Esse domínio (`IPOE.COM`) será referenciado como **domínio padrão** na interface BAS mais adiante.
- Se os usuários autenticarem por MAC/VLAN sem username explícito (comum em IPoE residencial), o domínio padrão da interface é quem determina qual `domain` (e, portanto, qual AAA/RADIUS/pool) será usado.

---

## 6. Pool de endereços IP para os assinantes

```
system-view
ip pool POOL_IPOE
 gateway-list 100.64.0.1
 network 100.64.0.0 mask 255.255.0.0
 lease day 1
 dns-list 8.8.8.8 1.1.1.1
commit
```

- Se preferir usar um **servidor DHCP externo** em vez de pool local, configure o NE8000 como **DHCP relay** na interface/BAS, apontando para o servidor DHCP real, em vez do `ip-pool` no domínio.

---

## 7. Configuração das VLANs

```
system-view
vlan batch 100 to 200
```

Se for necessário roteamento/gateway L3 tradicional (fora do contexto BRAS) você criaria uma VLANIF, mas em cenário **BRAS/IPoE**, o próprio NE8000 costuma atuar como gateway lógico por sessão/VLAN através da configuração de BAS — não é obrigatório ter uma `interface Vlanif` para cada VLAN de assinante.

---

## 8. Configuração da interface física e sub-interfaces

### 8.1 Interface principal com encapsulamento dot1q (uma VLAN por sub-interface)

```
system-view
interface GigabitEthernet1/0/0
 undo shutdown
 quit

interface GigabitEthernet1/0/0.100
 vlan-type dot1q 100
 quit
```

### 8.2 Alternativa: múltiplas VLANs em uma única sub-interface (QinQ ou faixa de VLANs)

```
interface GigabitEthernet1/0/0.1
 vlan-type dot1q 100 to 200
 quit
```

Use essa forma quando quiser tratar um **range de VLANs de assinantes** (ex.: 1 VLAN por cliente) em uma única sub-interface BAS, o que é muito comum em IPoE de banda larga residencial.

---

## 9. Configuração da interface BAS (o "coração" do IPoE)

A view **bas-interface** é onde se ativa efetivamente o IPoE na sub-interface e se definem os parâmetros de autenticação padrão.

```
interface GigabitEthernet1/0/0.100
 bas
  access-type layer2-subscriber default-domain authentication IPOE.COM
  authentication-method ipoe
  ipoe enable
  user-vlan 100
 quit
quit
```

Explicando os principais comandos:

- `access-type layer2-subscriber`: define que a sub-interface aceita usuários de acesso em Camada 2 (necessário tanto para PPPoE quanto IPoE; o tipo de sessão real é definido pelo protocolo detectado).
- `default-domain authentication IPOE.COM`: domínio padrão aplicado quando o usuário não fornece username/domínio explícito (cenário típico de IPoE residencial autenticado por MAC/VLAN).
- `ipoe enable`: habilita explicitamente o serviço IPoE na interface BAS.
- `user-vlan`: associa a(s) VLAN(s) de assinante à sessão BAS (em setups com range de VLANs, normalmente já herdado da sub-interface).

### 9.1 (Opcional) Definir método de geração de senha do usuário IPoE

Como IPoE normalmente não tem "login/senha" explícito do usuário final, o BRAS pode gerar a senha enviada ao RADIUS automaticamente:

```
interface GigabitEthernet1/0/0.100
 bas
  ipoe user-password vlan
 quit
```

- `ipoe user-password vlan`: usa o VLAN ID como senha (padrão comum).
- Alternativas: senha fixa configurada manualmente, ou uso do atributo Option 60 (Vendor-Class) do DHCP como senha.

### 9.2 (Opcional) DHCP relay em vez de pool local

Se os IPs vierem de um DHCP externo:

```
interface GigabitEthernet1/0/0.100
 dhcp select relay
 dhcp relay server-ip 10.10.20.20
 bas
  ipoe enable
 quit
```

---

## 10. Comandos de verificação

```
display bas-interface
display access-user
display access-user interface GigabitEthernet1/0/0.100
display aaa online-fail-record
display aaa offline-record
display radius-server template RADIUS_IPOE
display ip pool name POOL_IPOE
```

- `display access-user`: mostra sessões IPoE ativas (MAC, IP, VLAN, tempo online).
- `display aaa online-fail-record`: útil para depurar falhas de autenticação (RADIUS timeout, rejeição etc.).

---

## 11. Checklist de configuração (ordem recomendada)

1. Licenciar e ativar BRAS nas portas (`active port-bras`).
2. Criar template RADIUS (`radius-server template`).
3. Criar esquemas AAA (`authentication-scheme`, `accounting-scheme`).
4. Criar domínio ligando AAA + RADIUS + pool de IP (`aaa domain`).
5. Criar pool de IP (ou configurar DHCP relay).
6. Criar VLANs (`vlan batch`).
7. Criar sub-interface com encapsulamento dot1q apontando para a(s) VLAN(s).
8. Entrar na view `bas` da sub-interface e habilitar `ipoe enable` + `access-type` + `default-domain`.
9. Validar com `display access-user` simulando um cliente.

---

## 12. Observações finais

- Em produção, é comum segmentar **RADIUS de autenticação** e **RADIUS de accounting** em servidores diferentes, e usar **múltiplos domínios** para diferenciar planos comerciais (ex.: residencial x corporativo).
- Cenários com **QinQ** (dupla tag) exigem ajustes adicionais no `vlan-type` da sub-interface (`qinq` em vez de `dot1q`) e possivelmente no `access-limit` por combinação de VLAN externa/interna.
- Sempre valide o **shared-key** do RADIUS e a política de firewall/ACL entre o NE8000 e o servidor RADIUS — falhas de autenticação por timeout de rede são a causa mais comum de troubleshooting em ambientes novos.
- Para ambientes IPv6/dual-stack (muito comum em IPoE moderno), há comandos adicionais (`ipoe-service-type`, DHCPv6 relay/pool IPv6) não cobertos neste tutorial básico — posso detalhar isso se você precisar.

Se quiser, posso adaptar este tutorial para um cenário específico (QinQ, dual-stack IPv4/IPv6, múltiplos domínios comerciais, ou failover de RADIUS), é só me passar os detalhes do seu ambiente.
