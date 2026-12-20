# 🛡️ Análise Defensiva: Anatomia de Ransomwares, Keyloggers e Proteção de Dados

Projeto teórico e analítico desenvolvido para documentar o funcionamento interno de ameaças cibernéticas (Ransomware e Keylogger) sob a ótica de **Segurança Defensiva (Blue Team)**, explorando mecanismos de detecção, mitigação e resiliência de dados.

---

## 🎯 Objetivos do Estudo
* Compreender o ciclo de vida e a arquitetura lógica de ataques de sequestro de dados (**Ransomware**) e captura de credenciais (**Keylogger**).
* Identificar indicadores de comprometimento (**IoCs**) e comportamentos anômalos no sistema operacional e na rede.
* Mapear controles técnicos e administrativos para prevenir, detectar e responder a esses incidentes.

---

## 🔍 1. Análise Conceitual: Ransomware

O Ransomware é um tipo de malware projetado para negar o acesso a sistemas ou dados até que um resgate seja pago.

### Ciclo de Vida da Ameaça
1. **Acesso Inicial:** Geralmente ocorre via e-mails de *phishing*, exploração de serviços expostos (como RDP) ou uso de credenciais comprometidas.
2. **Reconhecimento e Descoberta:** O processo varre o sistema de arquivos local e unidades mapeadas em rede em busca de extensões específicas (documentos, bancos de dados, imagens).
3. **Inibição de Recuperação:** Tentativa de exclusão de cópias de sombra (*Volume Shadow Copies*) e desativação de serviços de backup locais.
4. **Criptografia Híbrida:**
   * **Criptografia Simétrica (ex: AES):** Utilizada para cifrar os arquivos rapidamente devido ao seu alto desempenho.
   * **Criptografia Assimétrica (ex: RSA):** Utilizada para cifrar a chave simétrica, garantindo que apenas o detentor da chave privada possa reverter o processo.
5. **Exibição da Nota de Resgate:** Criação de arquivos de texto ou alteração da interface informando as instruções de extorsão.

### Indicadores de Detecção (Blue Team)
* **Picos de I/O de Disco:** Leitura, escrita e renomeação em massa de arquivos em frações de segundo.
* **Alteração de Entropia:** Arquivos cifrados apresentam alta entropia (aleatoriedade de dados) em comparação a arquivos comuns.
* **Comandos Suspeitos:** Execução de utilitários nativos (como `vssadmin`, `wbadmin` ou `bcdedit`) para apagar backups do sistema.

---

## ⌨️ 2. Análise Conceitual: Keylogger

O Keylogger é um mecanismo de monitoramento que intercepta e registra as teclas pressionadas pelo usuário sem seu consentimento.

### Arquitetura de Funcionamento
1. **Interceptação de Eventos (Hooking):** O software registra ganchos (*hooks*) nas APIs do sistema operacional responsáveis por processar entradas de hardware, lendo os eventos antes ou simultaneamente às aplicações legítimas.
2. **Persistência e Evasão:** Execução em segundo plano sem janelas visíveis, utilizando técnicas de inicialização automática para sobreviver à reinicialização do sistema.
3. **Armazenamento e Exfiltração:** Os dados capturados são armazenados temporariamente em memória ou arquivos ocultos e enviados periodicamente para um servidor externo via protocolos comuns (HTTP/S, SMTP).

### Indicadores de Detecção (Blue Team)
* **Monitoramento de APIs:** Processos não assinados solicitando permissões de leitura global de eventos de entrada.
* **Tráfego de Rede Periódico (Beaconing):** Conexões de saída em intervalos regulares enviando pequenos pacotes de dados para domínios desconhecidos.

---

## 🛡️ 3. Estratégias de Defesa, Mitigação e Resposta

Para proteger a integridade e a confidencialidade dos dados contra essas ameaças, aplica-se a defesa em profundidade:

| Camada de Defesa | Controle Recomendado | Objetivo |
| :--- | :--- | :--- |
| **Backup e Recuperação** | **Regra 3-2-1 com Imutabilidade** | Manter 3 cópias dos dados, em 2 mídias diferentes, sendo 1 offline/imutável para restauração garantida sem pagar resgate. |
| **Endpoint (EDR/AV)** | **Detecção Comportamental** | Bloquear processos que tentem modificar arquivos em massa ou capturar eventos de teclado sem assinatura digital válida. |
| **Controle de Acesso** | **Princípio do Menor Privilégio** | Impedir que usuários comuns executem binários desconhecidos ou alterem configurações críticas do sistema. |
| **Autenticação** | **MFA (Autenticação Multifator)** | Mitigar o impacto de credenciais capturadas por keyloggers, exigindo um segundo fator de validação. |
| **Rede** | **Segmentação e Inspeção DNS/Firewall** | Bloquear comunicação de saída com servidores de Comando e Controle (C2) e restringir movimentação lateral (SMB/RDP). |

---

## 📚 Conclusão
A compreensão teórica de como malwares manipulam arquivos e eventos do sistema operacional é essencial para arquitetar defesas eficazes. A combinação de **monitoramento contínuo**, **gestão rigorosa de privilégios** e **backups imutáveis** forma a base principal para a resiliência cibernética.
