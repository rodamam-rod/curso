Para conduzir os testes sem nenhum risco para a minha máquina física ou para a internet, utilizei o **VirtualBox**, um software que permite emular computadores completos dentro do meu próprio sistema operacional. Dentro desse ambiente virtual, estruturei duas máquinas distintas:

* **Máquina 1 (Kali Linux):** Minha estação de trabalho principal, equipada com ferramentas voltadas para testes de segurança e diagnóstico de redes.
* **Máquina 2 (Metasploitable 2):** O alvo de treino. Trata-se de um sistema propositalmente construído com portas abertas, serviços antigos e falhas de configuração conhecidas, ideal para práticas educativas.

Para garantir que nenhum teste saísse do controle, configurei a placa de rede de ambas as máquinas em modo isolado (**Host-Only / Rede Interna**). Esse arranjo fez com que os dois computadores virtuais conversassem exclusivamente entre si e com a máquina física, sem conexão com a internet externa. Dessa forma, qualquer tráfego gerado permaneceu estritamente contido no laboratório.

| Dispositivo Virtual | Papel no Laboratório | Endereço IP Local |
| :--- | :--- | :--- |
| **Kali Linux** | Estação de Teste (Origem) | `192.168.56.101` |
| **Metasploitable 2** | Servidor de Treino (Alvo) | `192.168.56.102` |

Após inicializar as máquinas, verifiquei os endereços de rede interna e testei a comunicação entre elas. No terminal do Kali Linux, executei o teste de conectividade:

```bash
ping -c 4 192.168.56.102
A resposta foi imediata, confirmando que os pacotes estavam trafegando corretamente pela rede interna e que o ambiente estava pronto para os testes.

📝 Preparação das Listas de Teste (Wordlists Simples)
Para realizar os testes de forma rápida e didática, criei listas de palavras (conhecidas na área como wordlists). Uma wordlist nada mais é do que um arquivo de texto comum que reúne palpites prováveis: nomes de contas comuns e senhas rotineiras que usuários costumam escolher por descuido.
No terminal do Kali Linux, gerei dois arquivos simples utilizando os seguintes comandos:
ash
echo -e "msfadmin\nuser\nadmin\npostgres" > usuarios.txt
echo -e "123456\nadmin\npassword\nmsfadmin\nuser" > senhas.txt
O arquivo usuarios.txt reuniu os nomes de login a serem verificados, enquanto o senhas.txt guardou combinações comuns como sequências numéricas e termos padrão de fábrica.

🧪 Testes Simulados Realizados
1. Tentativas em Série no Serviço de Transferência de Arquivos (FTP)
O primeiro teste teve como foco o protocolo FTP, serviço utilizado para envio e download de arquivos em servidores. Minha intenção foi checar se o serviço possuía algum bloqueio ativo contra tentativas contínuas de autenticação incorreta.
Para simular as tentativas em alta velocidade, usei o utilitário Hydra, cruzando a lista de usuários com a de senhas diretamente contra o endereço do alvo:
Bash
hydra -L usuarios.txt -P senhas.txt ftp://192.168.56.102
Em poucos segundos, o programa testou as combinações e apontou credenciais válidas: msfadmin com a senha msfadmin, além de user com a senha user.
Para comprovar que o acesso era funcional, realizei a validação manual conectando diretamente pelo terminal:
Bash
ftp 192.168.56.102
Após digitar as credenciais descobertas, o servidor liberou o acesso imediato ao prompt do FTP, permitindo listar as pastas do sistema com o comando ls e confirmar a ausência de mecanismos de bloqueio por tentativas falhas.
No outro exercício, analisei o serviço de compartilhamento de arquivos e impressoras de rede (SMB), bastante comum em ambientes corporativos. Dividi a atividade em duas fases: primeiro, a identificação dos usuários cadastrados no servidor; em seguida, o teste de uma única senha provável contra todas as contas identificadas (estratégia chamada de password spraying, que evita travar contas individuais por excesso de tentativas).
Para listar as contas existentes sem necessidade de autenticação prévia, utilizei a ferramenta enum4linux:
Bash
enum4linux -U 192.168.56.102
O comando revelou uma série de contas válidas na máquina alvo (incluindo msfadmin, user, service e nobody). Com essa lista salva em um arquivo usuarios_encontrados.txt, utilizei a ferramenta CrackMapExec para aplicar a senha msfadmin em todas as contas em uma única passagem:
Bash
crackmapexec smb 192.168.56.102 -u usuarios_encontrados.txt -p 'msfadmin'
O terminal retornou um indicador visual positivo (+) para a conta msfadmin, comprovando que a credencial era idêntica ao nome de usuário. Para certificar a extensão do acesso, conectei manualmente via terminal:
Bash
smbclient -L //192.168.56.102 -U msfadmin
O comando listou todos os compartilhamentos e pastas disponíveis no servidor alvo, confirmando a vulnerabilidade.
A conclusão principal é que proteger uma rede exige menos ferramentas caras e mais medidas defensivas essenciais: senhas fortes, bloqueio de tentativas excessivas de login, desativação de serviços inúteis e autenticação em múltiplas etapas.
