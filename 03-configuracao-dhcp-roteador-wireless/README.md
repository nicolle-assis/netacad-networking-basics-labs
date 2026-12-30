# ✦ 03 — DHCP Configuration on a Wireless Router

<p align="center">
  <em>Automatic addressing, network configuration and connectivity verification.</em>
  <br>
  <em>Endereçamento automático, configuração de rede e verificação de conectividade.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LAB-03-282038?style=flat-square" alt="Lab 03">
  <img src="https://img.shields.io/badge/TOOL-CISCO%20PACKET%20TRACER-8878A0?style=flat-square" alt="Cisco Packet Tracer">
  <img src="https://img.shields.io/badge/STATUS-COMPLETED-D0C8A0?style=flat-square" alt="Completed">
</p>

---

## ❧ Overview | Visão Geral

**EN**

This laboratory explores DHCP configuration on a wireless router. The objective was to connect three PCs to the router, modify its LAN IP address and DHCP address pool, and configure the clients to obtain their IPv4 addresses automatically.

The activity also involved verifying the assigned network settings and testing connectivity between the devices.

**PT**

Este laboratório explora a configuração do DHCP em um roteador wireless. O objetivo foi conectar três computadores ao roteador, modificar seu endereço IP LAN e sua faixa de endereços DHCP, além de configurar os clientes para obter seus endereços IPv4 automaticamente.

A atividade também envolveu a verificação das configurações de rede atribuídas e a realização de testes de conectividade entre os dispositivos.

## 🗺️ Network Topology | Topologia de Rede

The simulated network consists of one wireless router connected to three PCs through Ethernet cables.

A rede simulada é composta por um roteador wireless conectado a três computadores por meio de cabos Ethernet.

<p align="center">
  <img src="screenshots/01-topologia.png" alt="Network topology with a wireless router and three connected PCs" width="85%">
</p>

## ⚙️ DHCP Configuration | Configuração do DHCP

**EN**

The router's default LAN IP address was changed to `192.168.5.1`. The DHCP server remained enabled, and its address pool was modified to define the starting address and maximum number of clients.

**PT**

O endereço IP LAN padrão do roteador foi alterado para `192.168.5.1`. O servidor DHCP permaneceu habilitado, e sua faixa de endereços foi modificada para definir o endereço inicial e o número máximo de clientes.

| Parameter / Parâmetro | Configuration / Configuração |
|---|---|
| Router IP Address | `192.168.5.1` |
| Subnet Mask | `255.255.255.0` |
| DHCP Server | Enabled |
| Starting IP Address | `192.168.5.126` |
| Maximum Number of Users | `75` |

<p align="center">
  <img src="screenshots/02-configuracao-dhcp.png" alt="Wireless router DHCP configuration" width="85%">
</p>

## 💻 IP Address Assignment | Atribuição de Endereços IP

**EN**

The three PCs were configured to obtain their IPv4 addresses automatically through DHCP.

After renewing the IP configuration, the clients received addresses from the configured DHCP pool.

**PT**

Os três computadores foram configurados para obter seus endereços IPv4 automaticamente por meio do DHCP.

Após a renovação da configuração IP, os clientes receberam endereços pertencentes à faixa DHCP configurada.

<p align="center">
  <img src="screenshots/03-atribuicao-enderecos-ip.png" alt="PC0 IPv4 configuration obtained through DHCP" width="85%">
</p>

| Device | IPv4 Address |
|---|---|
| Router | `192.168.5.1` |
| PC0 | `192.168.5.126` |
| PC1 | `192.168.5.127` |
| PC2 | `192.168.5.128` |

## 🔎 Connectivity Tests | Testes de Conectividade

**EN**

Connectivity was verified using the `ipconfig` and `ping` commands from the Command Prompt.

The tests checked communication between PC2, the wireless router and the other PCs.

**PT**

A conectividade foi verificada utilizando os comandos `ipconfig` e `ping` no Prompt de Comando.

Os testes verificaram a comunicação entre o PC2, o roteador wireless e os demais computadores.

```cmd
ipconfig
ping 192.168.5.1
ping 192.168.5.126
ping 192.168.5.127
```

<p align="center">
  <img src="screenshots/04-testes-conectividade.png" alt="Connectivity tests performed from PC2" width="85%">
</p>

## ✧ Results | Resultados

**EN**

The wireless router was successfully configured with a new LAN IP address and a modified DHCP address pool. The three PCs obtained their IPv4 configurations automatically, and connectivity was verified through ICMP echo requests.

**PT**

O roteador wireless foi configurado com sucesso utilizando um novo endereço IP LAN e uma faixa DHCP modificada. Os três computadores obtiveram suas configurações IPv4 automaticamente, e a conectividade foi verificada por meio de solicitações de eco ICMP.

## 🧰 Tools & Technologies | Ferramentas e Tecnologias

- **Cisco Packet Tracer** — Network simulation.
- **DHCP** — Automatic IPv4 address assignment.
- **IPv4** — Network addressing.
- **ICMP** — Connectivity testing through `ping`.
- **Ethernet** — Wired network connections.

## 📜 References | Referências

Cisco Networking Academy — Networking Basics.

**Activity:** 11.2.3 Packet Tracer – Configuração do DHCP em um Roteador Wireless (sem fio).

---

<p align="center">
  ✦ ─────────────── ❧ ─────────────── ✦
  <br>
  <em>Every configuration reveals another layer of the network.</em>
  <br>
  <em>Cada configuração revela mais uma camada da rede.</em>
</p>
