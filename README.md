# Cybersecurity Portfolio

Repositório técnico com laboratórios práticos, scripts de automação e relatórios investigativos voltados para **Cibersegurança Defensiva (Blue Team)**, **Segurança de Aplicações (AppSec / OWASP Top 10)**, **Linux** e **Análise de Vulnerabilidades**.

## Projetos Principais

| Projeto | Foco Técnico | Principais Ferramentas | Status |
| :--- | :--- | :--- | :--- |
| [01 - Network Traffic Analysis](./01-network-traffic-analysis) | Análise de pacotes, resolução DNS, TCP 3-way handshake e tráfego HTTP vs. HTTPS | Wireshark, TCP/IP, DNS, HTTP/TLS | Concluído |
| [02 - Linux Hardening & Automation](./02-linux-hardening-and-automation) | Auditoria básica de host Linux, análise de logs de autenticação e automação de checagens | Linux, Bash, Python, UFW, SSH | Concluído |
| [03 - Vulnerability & Web Security Lab](./03-vulnerability-and-web-security-lab) | Reconhecimento, validação manual de vulnerabilidades e mitigação baseada no OWASP Top 10 | Nmap, Burp Suite / cURL, OWASP Juice Shop | Concluído |

## Expansão SOC Júnior (Em Roadmap intensivo)

| Projeto | Foco Técnico | Status |
| :--- | :--- | :--- |
| `04-soc-home-lab-siem-telemetry` | Coleta de logs de endpoints (Linux/Windows Sysmon) e regras de detecção | Planejado |
| `05-soc-triage-playbooks-and-cases` | Triagem N1, análise de falsos positivos, mapeamento MITRE ATT&CK e playbooks | Planejado |
| `06-network-logs-and-incident-report` | Correlação de logs de rede/host, linha do tempo e relatório de incidente | Planejado |

## Metodologia e Boas Práticas

- **Foco na causa raiz:** validação manual das evidências em vez de depender apenas de varreduras automatizadas.
- **Documentação reproduzível:** cada laboratório segue uma estrutura padronizada (*Objetivo, Ambiente e Limitações, Evidências/Análise e Mitigação*).
- **Segurança e sanitização:** todos os testes são executados em ambientes controlados/isolados e todas as evidências publicadas são sanitizadas para remover dados sensíveis, identificadores locais ou capturas brutas.

## Contato

- **GitHub:** https://github.com/gabrielmi099
- **LinkedIn:** https://www.linkedin.com/in/gabriel-miranda-248421435/
