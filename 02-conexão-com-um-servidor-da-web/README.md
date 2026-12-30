# ✦ 02 — Connecting to a Web Server

**Cisco Networking Academy · Networking Basics · Cisco Packet Tracer**

![Status](https://img.shields.io/badge/Status-Completed-2ea44f?style=flat-square)
![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1675BC?style=flat-square)
![Topic](https://img.shields.io/badge/Topic-Network%20Communication-8878A0?style=flat-square)

## ❧ Overview | Visão Geral

**EN**

This lab explores IP communication between a client computer and a remote web server. Using Cisco Packet Tracer, the activity demonstrates how to verify network connectivity with the `ping` command and access a web page through its IP address.

**PT**

Este laboratório explora a comunicação IP entre um computador cliente e um servidor Web remoto. Utilizando o Cisco Packet Tracer, a atividade demonstra como verificar a conectividade de rede por meio do comando `ping` e acessar uma página Web utilizando seu endereço IP.

## 🗺️ Network Topology | Topologia da Rede

The provided network topology contains the devices required for communication between the source computer and the web server. No physical changes to the topology were required.

A topologia disponibilizada contém os dispositivos necessários para a comunicação entre o computador de origem e o servidor Web. Não foram necessárias alterações físicas na estrutura da rede.

![Network Topology](screenshots/01-topologia.png)

## ✦ Connectivity Test | Teste de Conectividade

The connectivity test was performed from PC0 using the `ping` command to reach the web server at `172.33.100.50`.

O teste de conectividade foi realizado a partir do PC0 utilizando o comando `ping` para alcançar o servidor Web no endereço `172.33.100.50`.

```bash
ping 172.33.100.50
```

The command generated ICMP Echo Request and Echo Reply messages to verify IP connectivity with the destination.

O comando gerou mensagens ICMP Echo Request e Echo Reply para verificar a conectividade IP com o destino.

![Ping Connectivity Test](screenshots/02-teste-ping.png)

## 🌐 Web Server Access | Acesso ao Servidor Web

After the connectivity test, the web browser on PC0 was used to access the server directly through its IP address.

Após o teste de conectividade, o navegador Web do PC0 foi utilizado para acessar o servidor diretamente por meio de seu endereço IP.

**Destination Address | Endereço de Destino:** `172.33.100.50`

![Web Server Access](screenshots/03-acesso-servidor-web.png)

## 📜 Results | Resultados

**EN**

The activity demonstrated IP communication between a client and a remote web server. Connectivity was checked using ICMP, followed by access to the server's web page through its IP address.

**PT**

A atividade demonstrou a comunicação IP entre um cliente e um servidor Web remoto. A conectividade foi verificada utilizando ICMP, seguida pelo acesso à página Web do servidor por meio de seu endereço IP.

**Key concepts practiced | Principais conceitos praticados:**

- IP connectivity | Conectividade IP
- ICMP and the `ping` command | ICMP e o comando `ping`
- IP addressing | Endereçamento IP
- Client-server communication | Comunicação cliente-servidor
- Web server access | Acesso a servidor Web

## 🧰 Tools & Technologies | Ferramentas e Tecnologias

- **Cisco Packet Tracer** — Network simulation and connectivity testing.
- **ICMP** — Network connectivity verification.
- **HTTP / Web Browser** — Access to the web server.

---

<sub>Independent educational project based on Cisco Networking Academy course material. Not affiliated with or officially endorsed by Cisco.</sub>
