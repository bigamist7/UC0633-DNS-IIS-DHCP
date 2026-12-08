# UC 00633 — Trabalho 2
## Configuração de DNS, IIS e DHCP

> **Autor:** João Pinto · hello@jcasanova.pt  
> **Data:** 16 de junho de 2026  
> **UC:** 00633

---

## Descrição

Implementação completa de uma infraestrutura de rede local com acesso à Internet em ambiente virtualizado, integrando os serviços **DNS**, **IIS** e **DHCP** num servidor Windows Server 2025, com firewall **OPNsense** como gateway.

---

## Infraestrutura

```
Internet (WAN)
     │
     │  192.168.24.0/24
     │
┌────▼─────────────────┐
│     OPNsense 25.1    │
│  WAN: 192.168.24.10  │
│  LAN: 192.168.73.254 │
└────┬─────────────────┘
     │
     │  192.168.73.0/24  (rede interna)
     ├──────────────────────────────────┐
     │                                  │
┌────▼──────────────────┐   ┌──────────▼──────────┐
│  Windows Server 2025  │   │   Windows 10 Client  │
│  DC-1 · morais.local  │   │   PC-LAB-01          │
│  IP: 192.168.73.1     │   │   IP: 192.168.73.200 │
│                       │   │   (via DHCP)         │
│  Serviços:            │   └─────────────────────┘
│  • IIS (web73 + web74)│
│  • DNS                │
│  • DHCP               │
└───────────────────────┘
```

---

## Endereçamento IP

| Dispositivo           | Interface | Endereço IP       | Observações                  |
|-----------------------|-----------|-------------------|------------------------------|
| OPNsense              | WAN (em0) | 192.168.24.10/24  | Gateway: 192.168.24.2        |
| OPNsense              | LAN (em1) | 192.168.73.254/24 | Gateway da rede interna      |
| Windows Server 2025   | Ethernet  | 192.168.73.1/24   | IP estático · DNS local      |
| Windows 10 (cliente)  | Ethernet  | 192.168.73.200/24 | Obtido via DHCP              |

---

## Serviços Configurados

### 1. OPNsense (Firewall / Router)

- Versão: **OPNsense 25.1 (amd64)**
- Interfaces: WAN (`em0`) e LAN (`em1`)
- Regras de firewall configuradas para permitir tráfego LAN → Internet
- NAT outbound automático para acesso à Internet
- Regras específicas: HTTP (80), HTTPS (443), ICMP

### 2. IIS (Internet Information Services)

Dois sites configurados com **host headers** distintos:

| Site    | Pasta            | Hostname       | Porta |
|---------|------------------|----------------|-------|
| web73   | `C:\sites\web73` | www.web73.com  | 80    |
| web74   | `C:\sites\web74` | www.web74.com  | 80    |

- Ficheiros `index.html` com codificação **UTF-8** (`<meta charset="UTF-8">`)

### 3. DNS

Zonas de pesquisa directa criadas:

| Zona       | Registo | Tipo   | IP destino    |
|------------|---------|--------|---------------|
| web73.com  | www     | A      | 192.168.73.1  |
| web74.com  | www     | A      | 192.168.73.1  |

- **Forwarder:** `8.8.8.8` (Google DNS) para resolução de nomes externos

### 4. DHCP

Scope **scope73** configurado:

| Parâmetro             | Valor                    |
|-----------------------|--------------------------|
| Intervalo de IPs      | 192.168.73.200 – 192.168.73.210 |
| Máscara               | 255.255.255.0            |
| Lease duration        | 8 dias                   |
| Opção 003 – Router    | 192.168.73.254           |
| Opção 006 – DNS       | 192.168.73.1             |
| Opção 015 – Domain    | morais.local             |

---

## Testes Realizados

### No Servidor (192.168.73.1)

```
ping 192.168.73.254   → OK  (gateway OPNsense)
ping 8.8.8.8          → OK  (Internet)
ping google.com       → OK  (resolução DNS externa)
ping www.web73.com    → OK  (resolução DNS interna)
ping www.web74.com    → OK  (resolução DNS interna)
```

### No Cliente Windows 10 (192.168.73.200)

```
ipconfig /release + ipconfig /renew  → IP 192.168.73.200 obtido via DHCP
http://www.web73.com                 → OK  (site interno)
http://www.web74.com                 → OK  (site interno)
http://www.iefp.pt                   → OK  (site externo via Internet)
```

---

## Estrutura de Ficheiros (Servidor)

```
C:\
└── sites\
    ├── web73\
    │   └── index.html        ← Site web73.com
    └── web74\
        └── index.html        ← Site web74.com
```

---

## Documentação

| Ficheiro | Descrição |
|----------|-----------|
| `UC00633_Trabalho2_JoaoPinto_v2.docx` | Relatório completo com capturas de ecrã |
| `README.md` | Este ficheiro |

---

## Ambiente de Virtualização

Todas as máquinas foram criadas e executadas em ambiente de virtualização local:

- **OPNsense 25.1** — FreeBSD 14.2, OpenSSL 3.0.15
- **Windows Server 2025** — Roles: AD DS, DHCP, DNS, IIS, File and Storage Services
- **Windows 10 x64** — Cliente de testes

---

*João Pinto · UC 00633 · 2026*
