# 01 — Wireless Router & Client Configuration

**Cisco Networking Academy · Networking Basics**

![Status](https://img.shields.io/badge/Status-Completed-2ea44f?style=flat-square)
![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1675BC?style=flat-square)
![Topic](https://img.shields.io/badge/Topic-Wireless%20Networking-6f42c1?style=flat-square)

## Overview | Visão Geral

This lab focuses on configuring a home network using a wireless router, wired devices, and wireless clients. The activity covers physical connections, DHCP configuration, wireless network setup, security implementation, and connectivity verification.

Esta atividade consiste na configuração de uma rede doméstica utilizando um roteador sem fio, dispositivos cabeados e clientes wireless. O exercício aborda conexões físicas, configuração DHCP, implementação da rede sem fio, segurança e testes de conectividade.

## Network Topology | Topologia da Rede

The initial environment contains the devices required to build the home network. The final topology represents the completed physical arrangement and connections.

O ambiente inicial apresenta os dispositivos necessários para a montagem da rede doméstica. A topologia final demonstra a disposição física e as conexões após a implementação.

### Initial Topology | Topologia Inicial

![Initial Network Topology](screenshots/01-topologia.png)

### Final Topology | Topologia Final

![Final Network Topology](screenshots/09-topologia-final.png)

## Configuration | Configuração

### 1. Physical Connections | Conexões Físicas

The network infrastructure was assembled using coaxial and Ethernet connections.

A infraestrutura foi montada utilizando conexões coaxiais e Ethernet, integrando o serviço de televisão, o modem a cabo, o roteador e os computadores.

![TV Connection](screenshots/02-conexao-tv.png)

### 2. DHCP Configuration | Configuração DHCP

The wireless router was configured to dynamically assign IP addresses to connected devices, with a maximum of 10 DHCP clients.

O roteador foi configurado para distribuir endereços IP automaticamente aos dispositivos conectados, com limite máximo de 10 clientes DHCP.

![DHCP Configuration](screenshots/03-configuracao-dhcp.png)

### 3. Wireless Network | Rede Sem Fio

The 2.4 GHz wireless radio was enabled, and the network name (SSID) was configured as **MyHome**.

O rádio wireless de 2,4 GHz foi habilitado, e o nome da rede (SSID) foi definido como **MyHome**.

![Wireless Configuration](screenshots/04-rede-wireless.png)

### 4. Wireless Security | Segurança Wireless

WPA2 Personal was selected to protect the wireless network against unauthorized access.

O protocolo WPA2 Personal foi selecionado para proteger a rede sem fio contra acessos não autorizados.

![WPA2 Security Configuration](screenshots/05-seguranca-wpa2.png)

## Connectivity Tests | Testes de Conectividade

After configuring the router, the wireless and wired clients were configured and tested to verify network connectivity.

Após a configuração do roteador, os clientes sem fio e cabeados foram configurados e submetidos a testes para verificar a conectividade.

### Wireless Client — Laptop

The laptop successfully connected to the wireless access point and obtained its network configuration.

O laptop estabeleceu conexão com o ponto de acesso sem fio e recebeu sua configuração de rede.

![Laptop Wireless Connection](screenshots/06-laptop-conectado.png)

### Web Server Access — Wireless Client

The wireless client was tested by accessing the simulated web server `skillsforall.srv`.

O cliente wireless foi testado por meio do acesso ao servidor web simulado `skillsforall.srv`.

![Wireless Client Connectivity Test](screenshots/07-teste-conectividade.png)

### Wired Client — Bedroom PC

The Bedroom PC was configured to obtain its IPv4 settings automatically through DHCP.

O Bedroom PC foi configurado para obter automaticamente suas informações IPv4 por meio do DHCP.

![Bedroom PC DHCP Configuration](screenshots/08-bedroom-pc-dhcp.png)

## Results | Resultados

The home network was successfully assembled and configured, enabling wired and wireless clients to obtain IP addresses through DHCP and access the simulated web server.

A rede doméstica foi montada e configurada com sucesso, permitindo que os clientes cabeados e sem fio obtivessem endereços IP por DHCP e acessassem o servidor web simulado.

**Key concepts practiced | Principais conceitos praticados:**

- Home network infrastructure | Infraestrutura de rede doméstica
- Ethernet and coaxial connections | Conexões Ethernet e coaxiais
- DHCP and IPv4 addressing | DHCP e endereçamento IPv4
- Wireless LAN and SSID | Rede LAN sem fio e SSID
- WPA2 Personal security | Segurança WPA2 Personal
- Connectivity verification | Verificação de conectividade

## Tools & Technologies | Ferramentas e Tecnologias

- **Cisco Packet Tracer** — Network simulation and configuration.
- **Networking Basics** — Cisco Networking Academy course.

## References | Referências

- Cisco Networking Academy — *Networking Basics*.
- Practical activity: *Configure a Wireless Router and Clients*.

---

<sub>Independent educational project based on Cisco Networking Academy course material. Not affiliated with or officially endorsed by Cisco.</sub>
