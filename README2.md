Análise Conceitual e Defesa contra Ransomware e Keyloggers
No cenário atual de ameaças cibernéticas, compreender a lógica por trás do comportamento de malwares é um passo essencial para construir defesas eficazes. Este documento registra o estudo conceitual de duas categorias críticas de ameaças — **Ransomware** e **Keyloggers** — e consolida as principais práticas de segurança defensiva (Blue Team) para mitigá-las no mundo real.

## 2. Ransomware: Visão Conceitual
O **Ransomware** é um tipo de software malicioso projetado para negar o acesso a dados ou sistemas, geralmente por meio de criptografia, exigindo o pagamento de um resgate para restaurar a disponibilidade das informações.

### Ciclo de Vida em Alto Nível
1. **Vetor de Entrada (Entrega):** Geralmente ocorre por meio de *phishing* (e-mails com anexos ou links maliciosos), exploração de vulnerabilidades não corrigidas em serviços expostos à internet (como RDP) ou uso de credenciais comprometidas.
2. **Execução e Persistência:** O malware é executado na máquina da vítima e busca garantir que continuará ativo mesmo após a reinicialização do sistema.
3. **Descoberta e Movimentação Lateral:** Em ataques mais avançados, o invasor mapeia a rede para localizar servidores de arquivos, controladores de domínio e, principalmente, **sistemas de backup**, tentando comprometê-los antes da criptografia.
4. **Criptografia:** O malware percorre diretórios selecionados e criptografa arquivos com extensões específicas (documentos, planilhas, bancos de dados, imagens), frequentemente utilizando uma combinação de criptografia simétrica (rápida para grandes volumes de dados) e assimétrica (para proteger a chave simétrica).
5. **Extorsão (Nota de Resgate):** Após concluir o processo, um arquivo de texto ou imagem é exibido com instruções para o pagamento. Muitos grupos modernos praticam a **dupla extorsão**, também exfiltrando dados antes de criptografá-los para ameaçar sua divulgação pública.

## 3. Keyloggers: Visão Conceitual
Um **Keylogger** é uma ferramenta de monitoramento (que pode ser software ou hardware) capaz de registrar as teclas pressionadas em um dispositivo, visando capturar informações sensíveis como senhas, dados bancários e conversas privadas.

## 4. Estratégias de Detecção, Mitigação e Proteção
A proteção eficaz contra ambas as ameaças exige uma abordagem de **defesa em profundidade** (múltiplas camadas de segurança), garantindo que, se uma barreira falhar, outra contenha o incidente.

### 4.1. Antivírus e EDR (Endpoint Detection and Response)
* **Além das Assinaturas:** Antivírus tradicionais dependem de assinaturas de malwares conhecidos. Soluções modernas de **EDR** utilizam análise comportamental e heurística para identificar ações suspeitas em tempo real.
* **Detecção de Ransomware:** Monitora alterações rápidas e em massa em arquivos, tentativas de exclusão de cópias de sombra (backups locais do sistema) e uso anômalo de APIs de criptografia.
* **Detecção de Keylogger:** Identifica processos desconhecidos que tentam registrar *hooks* globais de teclado ou injetar código em outros aplicativos.

uma otima estratégia sao Backups 
A principal defesa para garantir a recuperação contra ransomware sem pagar resgate é uma rotina sólida de backups:
* **3** cópias dos dados (1 original + 2 backups).
* **2** tipos diferentes de mídia de armazenamento (ex.: servidor local e nuvem).
* **1** cópia **offline (air-gapped)** ou **imutável** (que não pode ser alterada ou apagada por um período definido), protegendo os dados caso a rede inteira seja comprometida.
* **Testes Regulares:** Um backup só é confiável se for testado periodicamente por meio de simulações de restauração.


