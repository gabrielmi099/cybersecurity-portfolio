# Lab 01: Análise de Tráfego de Rede e Inspeção de Protocolos

## Objetivo
Capturar, filtrar e analisar pacotes de rede em ambiente controlado utilizando **Wireshark** para validar o funcionamento dos protocolos de resolução de nomes, estabelecimento de sessão e transporte de dados em texto claro versus criptografado, conectando cada etapa à perspectiva de defesa e monitoramento de rede (SOC).

## Ambiente e Ferramentas
* **Sistema Operacional:** Windows (Host local)
* **Analisador de Protocolos:** Wireshark
* **Geração de Tráfego:** `nslookup` e `curl` (CLI)
* **Alvo de Teste:** `example.com`

---

## Metodologia e Evidências

### 1. Resolução DNS (`01-dns-resolution.png`)
* **Comando executado:** `nslookup example.com`
* **Filtro Wireshark:** `dns`
* **Análise Técnica:** A captura registra a consulta (`Standard query A example.com`) enviada ao resolvedor local e a resposta (`Standard query response`) retornando os registros tipo `A` (`104.20.23.154` e `172.66.147.243`) com o respectivo tempo de cache (TTL).
* **Relevância Defensiva:** O monitoramento de consultas DNS permite identificar comunicação com domínios maliciosos, algoritmos de geração de domínios (DGA) e tentativas de exfiltração via *DNS tunneling*.

![Resolução DNS](evidence/01-dns-resolution.png)

---

### 2. Estabelecimento de Sessão TCP — 3-Way Handshake (`02-tcp-handshake.png`)
* **Comando executado:** `curl -I http://example.com`
* **Filtro Wireshark:** `tcp.flags.syn == 1` / filtro por fluxo IPv6
* **Análise Técnica:** Antes da transferência de dados HTTP, cliente e servidor estabelecem a conexão confiável em três etapas na porta `80`:
  1. `[SYN]` (`Flags: 0x002`, `Seq=0`) — solicitação inicial de sincronização.
  2. `[SYN, ACK]` (`Seq=0`, `Ack=1`) — confirmação e sincronização do servidor.
  3. `[ACK]` (`Seq=1`, `Ack=1`) — confirmação final do cliente.
* **Relevância Defensiva:** A inspeção das flags TCP auxilia na detecção de varreduras de portas (*SYN Scan*), anomalias de sessão e ataques de negação de serviço (*SYN Flood*).

![TCP 3-Way Handshake](evidence/02-tcp-handshake.png)

---

### 3. Tráfego HTTP em Texto Claro vs. HTTPS Criptografado (`03-http-cleartext.png` e `04-https-encrypted.png`)
* **Comandos executados:**
  * HTTP: `curl http://example.com` (filtro `http` + *Follow -> HTTP Stream*)
  * HTTPS: `curl -I https://example.com` (filtro `tls`)
* **Análise Técnica:**
  * **HTTP (Porta 80):** Toda a requisição (`GET / HTTP/1.1`, `Host`, `User-Agent`) e a resposta HTML trafegam legíveis em texto claro na rede.
  * **HTTPS (Porta 443 / TLSv1.3):** O tráfego inicia com a negociação criptográfica (`Server Hello`, `Change Cipher Spec`) e encapsula o protocolo HTTP dentro de registros `Application Data` cifrados, impedindo a leitura do payload por terceiros na rede.
* **Relevância Defensiva:** Demonstra o risco de exposição de credenciais e tokens em protocolos sem criptografia (suscetíveis a *sniffing* e *Man-in-the-Middle*) e a necessidade do uso obrigatório de TLS moderno em serviços expostos.

![HTTP em Texto Claro](evidence/03-http-cleartext.png)
![HTTPS Criptografado](evidence/04-https-encrypted.png)

---

## Sanitização e Boas Práticas
* Endereços IP privados da rede local (RFC 1918) e prefixos IPv6 do host de origem foram mascarados nas capturas de tela antes da publicação.
* Arquivos brutos de captura (`.pcap` / `.pcapng`) foram excluídos do controle de versão via `.gitignore`.
