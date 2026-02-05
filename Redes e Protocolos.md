# Redes e Protocolos: Fundamentos da Infraestrutura Web

---
## 🔖 Parte 1: Infraestrutura (LAN, WAN e Internet)

### 1. O Conceito em 1 frase
A Web é um mecanismo de **solicitação e resposta** que utiliza uma infraestrutura global (Internet) para compartilhar recursos (HTML, JSON, Arquivos) entre um Cliente (Navegador) e um Servidor, passando por diversos intermediários.

### 2. O Problema Original
Antes da internet, as aplicações rodavam isoladas localmente. O problema era: **Como compartilhar dados instantaneamente entre locais geográficos distantes** (ex: Universidades nos EUA e Brasil)?
*   *Solução:* Criar uma rede de redes interconectadas.

### 3. Arquitetura: Tipos de Rede
1.  **LAN (Local Area Network):** Alta velocidade, baixa latência, privada (Ex: Intranet da empresa).
2.  **WAN (Wide Area Network):** Conecta várias LANs geograficamente (Ex: Conexão entre filiais).
3.  **Internet:** Rede pública global, colaborativa e "hostil" (sem segurança nativa).

> **🧠 Nota do Arquiteto (Latência):**
> Quando você migra de um Monolito (tudo na mesma memória/LAN) para Microsserviços (comunicação via rede), a latência aumenta drasticamente.
> *   **Solução:** Usamos **Caches (Redis)** para simular a velocidade da LAN e **Circuit Breakers** para lidar com falhas de rede.

---

## 🔖 Parte 2: O Protocolo TCP/IP (A Língua da Internet)

### 1. Definição Importante
**TCP/IP** não é um protocolo único, é uma **Pilha de Protocolos** (Suite).
*   **TCP/IP:** O modelo completo (as camadas).
*   **TCP:** Apenas um protocolo específico da camada de transporte.

### 2. As 4 Camadas do Modelo (Top-Down)

#### A. Camada de Aplicação (Onde o Java/Spring vive)
É a camada mais próxima do usuário e do seu código.
*   **Protocolos:** HTTP, HTTPS, FTP, SMTP.
*   **No seu dia a dia:** Quando você cria um `@RestController` no Spring, você está definindo regras nesta camada. O navegador é o cliente desta camada.
*   **Ferramenta de Debug:** `curl -v https://alura.com.br` (Mostra os headers HTTP).

#### B. Camada de Transporte (O "Caminhão" de Dados)
Define **como** os dados saem do ponto A e chegam no ponto B. Garante a entrega (ou não).
*   **Protocolos Principais:**
    *   **TCP (Transmission Control Protocol):** Confiável. Garante que os dados chegaram e na ordem certa. (Usado na Web, Bancos de Dados).
    *   **UDP (User Datagram Protocol):** Rápido, mas não garante entrega. (Usado em Streaming, Jogos, Chamadas de Vídeo).
*   **Ferramenta de Debug:** `telnet alura.com.br 80` (Abre um túnel TCP puro. Se falhar, a porta está fechada ou o firewall bloqueou).

> **🧠 Nota do Arquiteto (Conexões):**
> O comando `telnet` é vital para **debugar infraestrutura**. Se sua aplicação Java não conecta no Banco de Dados, antes de checar a senha, faça um `telnet ip-do-banco 5432`. Se não conectar, é problema de rede (Firewall/Security Group), não de código.

#### C. Camada de Rede (O GPS)
Responsável pelo **Roteamento**. Escolhe o melhor caminho para o pacote viajar pelo mundo.
*   **Conceito chave:** Endereço IP (Internet Protocol).
*   **Analogia:** O GPS que decide se você vai pela rodovia principal ou pelo atalho.

#### D. Camada de Interface de Rede / Física
O hardware real. Cabos, Placas de Rede, Wi-Fi, Sinais Elétricos.
*   **Identificador:** **MAC Address** (Endereço físico da placa de rede).
*   **Ferramenta:** `ipconfig /all` (Windows) ou `ifconfig` (Linux).

---

## 🛠️ Toolkit do Arquiteto (Comandos citados)

| Comando | Camada TCP/IP | Para que serve na prática? |
| :--- | :--- | :--- |
| `curl -v [url]` | Aplicação (HTTP) | Testar se sua API REST está respondendo, ver Status Code e Headers de resposta. |
| `telnet [host] [port]` | Transporte (TCP) | Testar se uma porta está aberta (Conectividade básica). Ex: Verificar se o Docker liberou a porta. |
| `ipconfig /all` | Física/Rede | Descobrir o IP da sua máquina e o MAC Address para configurações de rede local. |

---

## 3. Trade-offs e Insights de Arquitetura

### Por que dividir em camadas?
*   **Encapsulamento:** O Java (Aplicação) não precisa saber se você está usando Wi-Fi ou Cabo (Física). O Sistema Operacional abstrai isso.
*   **Interoperabilidade:** Um servidor Linux pode falar com um celular Android porque ambos respeitam as camadas, independente do hardware.

### Segurança em Camadas
*   **HTTPS (Aplicação):** Encripta a mensagem (o conteúdo da carta).
*   **VPN (Rede/Transporte):** Encripta o túnel (o caminhão blindado).
*   *Nota:* Mesmo com VPN, se usar HTTP (sem S), o administrador da VPN pode ler seus dados. Por isso usamos os dois.

---

## 5. Dúvidas para Aprofundamento (Pesquisar ou Perguntar)
1.  **Diferença TCP vs UDP:** Por que usamos TCP para banco de dados e não UDP? (Importante para entender integridade de dados).
2.  **Portas:** O vídeo falou de `telnet`, mas o que é uma "Porta" (ex: 80, 443, 8080) na camada de transporte?
3.  **DNS:** Como o computador transforma "alura.com.br" em um endereço IP numérico para a camada de Rede usar?
   
   