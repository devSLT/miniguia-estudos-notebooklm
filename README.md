# 📚 Caderno Temático - Roadmap para Cyber Security: Fundamentos de Redes de Computadores

## 📖 Contexto e Objetivos

### Tema Escolhido
**Redes de Computadores (Networking)** como base para uma carreira em **Cyber Security**.

### Contexto

A segurança da informação depende diretamente do entendimento sobre como os dispositivos se comunicam. Antes de estudar pentest, análise de vulnerabilidades, SOC, Blue Team ou Red Team, é essencial dominar os fundamentos de redes de computadores.

Este caderno temático foi desenvolvido utilizando o **NotebookLM** como ferramenta de apoio aos estudos, reunindo materiais confiáveis e aplicando engenharia de prompts para consolidar o conhecimento.

### Objetivos

Este estudo possui como objetivos:

- Construir uma base sólida em Redes de Computadores;
- Compreender protocolos, equipamentos e arquiteturas de rede;
- Desenvolver uma visão técnica voltada para Segurança da Informação;
- Criar um roadmap de estudos para ingressar na área de Cyber Security;
- Produzir materiais reutilizáveis para futuras revisões.

---

# 📚 Curadoria de Fontes

## Fontes em Texto

### IBM - O que é Networking?
https://www.ibm.com/br-pt/think/topics/networking

Resumo:
- Conceitos fundamentais de redes
- Comunicação entre dispositivos
- Tipos de redes
- Benefícios do Networking

---

### IFPR - Instalador e Reparador de Redes de Computadores (PDF)

https://ifpr.edu.br/pronatec/wp-content/uploads/sites/46/2012/07/Instalador_e_Reparador_de_Redes_de_Computadores.pdf

Resumo:
- Topologias
- Cabeamento
- Equipamentos
- Configuração básica
- Protocolos

---

### SolarWinds - Network Protocols

https://www.solarwinds.com/resources/it-glossary/network-protocols

Resumo:
- Protocolos TCP/IP
- UDP
- DNS
- DHCP
- HTTP
- HTTPS
- FTP
- SSH

---

## Fontes em Vídeo

### Introdução a Redes de Computadores
https://www.youtube.com/watch?v=Ilk7UXzV_Qc

---

### Fundamentos de Redes
https://www.youtube.com/watch?v=p3vaaD9pn9I

---

### Modelo OSI e TCP/IP
https://www.youtube.com/watch?v=J7fI_jH7L84

---

### Protocolos de Rede
https://www.youtube.com/watch?v=5OoX_cRLaNM

---

# 🧠 Engenharia de Prompts

Durante o estudo, diferentes estratégias de prompts foram utilizadas para extrair respostas mais completas do NotebookLM.

---

## Prompt 1

> Seja um profissional em Cyber Security que irá me orientar durante toda minha carreira. Quero aprender da forma utilizada por profissionais da área.

### Objetivo

Definir o papel da IA como um mentor técnico.

---

## Prompt 2

> Monte um roadmap completo para que eu consiga entrar na área de Cyber Security começando obrigatoriamente por Redes de Computadores.

### Resultado

Foi criado um roadmap semelhante ao utilizado por profissionais:

- Networking
- Sistemas Operacionais
- Linux
- Windows
- TCP/IP
- Segurança de Redes
- Firewalls
- Wireshark
- Active Directory
- Cloud
- Pentest
- Blue Team
- Red Team

---

## Prompt 3

> Explique Redes de Computadores como se estivesse ensinando alguém que nunca teve contato com tecnologia.

### Resultado

A IA respondeu utilizando exemplos do cotidiano, facilitando o entendimento inicial.

---

## Prompt 4

> Explique agora de forma técnica, como seria cobrado em uma entrevista para Analista de Segurança.

### Resultado

As respostas passaram a incluir:

- protocolos
- portas
- equipamentos
- VLANs
- roteamento
- switches
- firewall
- CIDR
- subnetting

---

## Prompt 5

> Faça perguntas para testar meu conhecimento após cada assunto estudado.

### Resultado

Foram gerados quizzes e perguntas práticas.

---

# ⚠️ Troubleshooting (Cicatrizes)

Durante os testes foram encontradas algumas dificuldades.

## Problema

A IA respondia de forma muito superficial.

### Solução

Adicionar contexto ao prompt.

Exemplo:

❌ Explique Redes.

✔️ Explique Redes de Computadores utilizando exemplos práticos, linguagem técnica e relacionando com Segurança da Informação.

---

## Problema

As respostas eram muito longas.

### Solução

Solicitar respostas em tópicos.

Exemplo:

> Responda em tópicos e destaque apenas os conceitos mais importantes.

---

## Problema

Os assuntos eram apresentados sem ordem.

### Solução

Solicitar um roadmap.

Exemplo:

> Organize os estudos na sequência utilizada por profissionais de Cyber Security.

---

# 📖 Miniguia de Estudos

## O que é Networking?

Networking é o conjunto de tecnologias responsáveis pela comunicação entre computadores, servidores, dispositivos móveis e equipamentos de rede.

Sem Networking:

- não existe Internet;
- não existe comunicação entre sistemas;
- não existe Segurança da Informação.

---

## Principais Componentes

- Switch
- Roteador
- Firewall
- Access Point
- Servidores
- Clientes
- Modem

---

## Modelos de Referência

### Modelo OSI

1. Física
2. Enlace
3. Rede
4. Transporte
5. Sessão
6. Apresentação
7. Aplicação

---

### Modelo TCP/IP

- Acesso à Rede
- Internet
- Transporte
- Aplicação

---

## Protocolos Importantes

| Protocolo | Função |
|------------|--------|
| TCP | Comunicação confiável |
| UDP | Comunicação rápida |
| HTTP | Navegação Web |
| HTTPS | Navegação segura |
| DNS | Tradução de nomes |
| DHCP | Distribuição automática de IP |
| FTP | Transferência de arquivos |
| SSH | Acesso remoto seguro |
| ICMP | Diagnóstico de rede |

---

## Conceitos Fundamentais

- IP
- Máscara de Rede
- Gateway
- DNS
- MAC Address
- VLAN
- NAT
- VPN
- Subnetting
- CIDR

---

# 📚 Glossário

## IP

Endereço lógico utilizado para identificar dispositivos em uma rede.

---

## MAC Address

Endereço físico da placa de rede.

---

## Gateway

Equipamento responsável por encaminhar o tráfego entre diferentes redes.

---

## DNS

Sistema responsável por converter nomes em endereços IP.

---

## DHCP

Servidor responsável por distribuir endereços IP automaticamente.

---

## Firewall

Sistema que controla o tráfego de entrada e saída da rede.

---

## TCP

Protocolo orientado à conexão que garante entrega dos pacotes.

---

## UDP

Protocolo sem conexão utilizado quando velocidade é prioridade.

---

## VLAN

Segmentação lógica de uma rede física.

---

## VPN

Rede privada virtual utilizada para comunicação segura.

---

# 🚀 Prompts Reutilizáveis

## Para aprender um assunto

> Explique este assunto do nível iniciante até o avançado utilizando exemplos práticos.

---

## Para revisão

> Faça um resumo em tópicos destacando apenas os conceitos essenciais.

---

## Para entrevistas

> Faça perguntas técnicas que costumam aparecer em entrevistas para Analista de Cyber Security.

---

## Para exercícios

> Crie 10 questões de múltipla escolha sobre Redes de Computadores com gabarito comentado.

---

## Para aprofundamento

> Quais conhecimentos devo dominar antes de estudar o próximo assunto do roadmap?

---

## Para laboratório

> Crie um laboratório prático utilizando Packet Tracer ou máquinas virtuais para praticar os conceitos estudados.

---

# 📈 Próximos Passos do Roadmap

Após concluir Networking, o plano de estudos seguirá a seguinte sequência:

- Sistemas Operacionais (Windows e Linux)
- Administração Linux
- Administração Windows
- TCP/IP Avançado
- Segurança de Redes
- Firewalls
- Wireshark
- Active Directory
- Virtualização
- Cloud Computing
- Hardening
- SIEM
- Blue Team
- Red Team
- Pentest
- Web Security
- OWASP Top 10
- Criptografia
- Programação para Segurança (Python e Bash)
- Certificações (Security+, Network+, eJPT, PNPT, CEH, etc.)

---

# ✅ Conclusão

Este caderno temático representa a primeira etapa da minha preparação para ingressar na área de Cyber Security. O foco inicial em Redes de Computadores fornece a base necessária para compreender o funcionamento das comunicações entre dispositivos, protocolos e serviços, conhecimentos indispensáveis para atuar em segurança ofensiva e defensiva.

A utilização do NotebookLM permitiu organizar diferentes fontes de estudo, comparar conteúdos e consolidar o aprendizado por meio de engenharia de prompts, tornando o processo mais estruturado e eficiente. Este material servirá como referência para futuras revisões e para a continuidade do roadmap de formação em Segurança da Informação.
