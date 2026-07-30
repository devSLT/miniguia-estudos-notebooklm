# 📚 Caderno Temático: Fundamentos de Arquitetura de Redes e Protocolos

> Material desenvolvido a partir da análise dos documentos carregados no **NotebookLM**, utilizando exclusivamente as fontes selecionadas para estudo.

---

# Sumário

- [1. Contexto e Objetivos](#1-contexto-e-objetivos)
- [2. Curadoria das Fontes](#2-curadoria-das-fontes)
- [3. Engenharia de Prompts](#3-engenharia-de-prompts)
- [4. Miniguia de Estudo](#4-miniguia-de-estudo)
- [5. Glossário](#5-glossário)
- [6. Prompts Reutilizáveis](#6-prompts-reutilizáveis)
- [7. Referências](#7-referências)

---

# 1. Contexto e Objetivos

## Contexto

O tema escolhido para este caderno temático foi **Fundamentos de Arquitetura de Redes e Protocolos**.

Os documentos analisados abordam desde os conceitos básicos das redes de computadores até tecnologias modernas utilizadas em ambientes corporativos e computação em nuvem, incluindo modelos de referência (OSI e TCP/IP), dispositivos de rede, protocolos de comunicação, roteamento, virtualização e segurança.

Todo o material foi produzido utilizando como base exclusiva os documentos carregados no NotebookLM, permitindo consolidar os principais conceitos estudados durante a pesquisa.

## Objetivos

Este caderno possui como objetivos:

- Compreender os fundamentos das redes de computadores;
- Estudar o funcionamento dos modelos OSI e TCP/IP;
- Entender a função dos principais dispositivos de rede;
- Identificar aplicações práticas dos protocolos utilizados na Internet;
- Conhecer boas práticas de infraestrutura e roteamento;
- Consolidar conhecimentos para estudos futuros em infraestrutura, computação em nuvem e cibersegurança.

---

# 2. Curadoria das Fontes

Todos os documentos abaixo foram selecionados, analisados e enviados ao **NotebookLM**, servindo como base exclusiva para a elaboração deste material.

## 1. Instalador e Reparador de Redes de Computadores (IFPR)

**Tipo:** PDF

**Resumo**

Material técnico abrangente sobre fundamentos de redes, meios físicos, dispositivos, topologias, modelo OSI e TCP/IP.

**Principais tópicos**

- Modelo OSI
- TCP/IP
- Cabos
- Topologias
- Switches
- Roteadores
- LAN, MAN e WAN

**Contribuição**

Forneceu toda a base conceitual utilizada neste estudo.

**Link**

https://ifpr.edu.br/pronatec/wp-content/uploads/sites/46/2012/07/Instalador_e_Reparador_de_Redes_de_Computadores.pdf

---

## 2. IBM — O que é Rede de Computadores?

**Tipo:** Artigo

**Resumo**

Apresenta os conceitos modernos de redes, computação em nuvem e arquiteturas Cliente-Servidor e P2P.

**Principais tópicos**

- Redes corporativas
- Computação em nuvem
- Componentes de rede
- Arquiteturas

**Contribuição**

Complementou os conceitos tradicionais com aplicações modernas.

---

## 3. BGP vs OSPF – Catchpoint

**Tipo:** Artigo Técnico

**Resumo**

Comparação entre os protocolos de roteamento OSPF e BGP.

**Principais tópicos**

- Roteamento
- Convergência
- Escalabilidade
- Recursos computacionais

**Contribuição**

Auxiliou na compreensão das vantagens e limitações dos protocolos.

---

## 4. VXLAN Networking Documentation

**Tipo:** Documentação Técnica

**Resumo**

Apresenta o funcionamento da virtualização de redes através do VXLAN.

**Principais tópicos**

- VXLAN
- VLAN
- Datacenters
- Virtualização

**Contribuição**

Introduziu conceitos modernos utilizados em ambientes Cloud.

---

## 5. SolarWinds — Network Protocols

**Tipo:** Glossário Técnico

**Resumo**

Documentação sobre protocolos de comunicação utilizados nas redes.

**Principais tópicos**

- TCP
- UDP
- HTTP
- ICMP
- SNMP

**Contribuição**

Serviu como referência para os protocolos presentes no glossário e nos estudos.

---

# 3. Engenharia de Prompts

Durante o desenvolvimento deste caderno temático utilizei o NotebookLM para sintetizar informações presentes nos documentos enviados.

## Perguntas Estratégicas

- Qual a diferença entre o Modelo OSI e TCP/IP?
- Como funciona uma rede LAN?
- Qual a função de um Switch?
- Como o OSPF funciona?
- Quando utilizar BGP?
- O que é VXLAN?
- Como funciona o HTTP/3?
- Qual a diferença entre TCP e UDP?
- O que é SASE?
- Como projetar redes escaláveis?

---

## Prompts Utilizados

### Prompt 1

> Explique de forma simples o Modelo OSI utilizando apenas os documentos enviados.

**Objetivo**

Compreender a estrutura das sete camadas.

**Resultado**

Foi apresentada uma descrição organizada das sete camadas do modelo OSI.

**Fonte**

Instalador e Reparador de Redes de Computadores.

---

### Prompt 2

> Qual a diferença entre LAN, MAN e WAN?

**Objetivo**

Entender a classificação das redes.

**Resultado**

O NotebookLM apresentou exemplos e diferenças de abrangência geográfica.

**Fonte**

IFPR + IBM.

---

### Prompt 3

> Compare Hub, Switch e Roteador.

**Objetivo**

Entender os dispositivos de rede.

**Resultado**

Foi apresentada uma comparação entre suas funções e respectivas camadas do modelo OSI.

---

### Prompt 4

> Explique VXLAN e suas vantagens.

**Objetivo**

Estudar virtualização de redes.

**Resultado**

O NotebookLM explicou o encapsulamento, escalabilidade e aplicações em Data Centers.

---

### Prompt 5

> Compare OSPF e BGP.

**Objetivo**

Compreender os protocolos de roteamento.

**Resultado**

Foram apresentadas diferenças de utilização, convergência e escalabilidade.

---

## Troubleshooting (Cicatrizes)

Durante o uso do NotebookLM observei alguns desafios para obter respostas mais precisas.

### Respostas muito amplas

Inicialmente utilizei perguntas como:

> Explique tudo sobre roteamento.

As respostas eram muito extensas.

**Solução**

Passei a fazer perguntas específicas, como:

> Compare OSPF e BGP destacando vantagens e limitações.

---

### Informações distribuídas entre vários documentos

Alguns conceitos estavam divididos em documentos diferentes.

**Solução**

Solicitei ao NotebookLM que combinasse as informações em uma única resposta.

---

### Necessidade de exemplos

Alguns conceitos ficaram muito abstratos.

**Solução**

Passei a incluir nos prompts:

> Utilize exemplos práticos.

Isso tornou as respostas muito mais fáceis de compreender.

---

# 4. Miniguia de Estudo

## Resumo Estruturado

### Fundamentos

- Redes de computadores
- Topologias
- Meios físicos
- Dispositivos

### Modelos

- OSI
- TCP/IP

### Protocolos

- TCP
- UDP
- HTTP/3
- ICMP
- SNMP

### Roteamento

- OSPF
- BGP

### Tecnologias Modernas

- VXLAN
- SD-WAN
- SASE
- TLS 1.3
- WireGuard

---

## Conceitos Fundamentais

- Modelo OSI
- Modelo TCP/IP
- Endereço MAC
- Endereço IP
- Switch
- Hub
- Roteador
- Encapsulamento
- Comutação

---

## Fluxo de Funcionamento

1. O host envia um quadro.
2. O Switch identifica o MAC de destino.
3. O quadro é encaminhado para a porta correta.
4. Caso o destino seja outra rede, o roteador recebe o pacote.
5. O roteador determina o melhor caminho até o destino.

---

## Boas Práticas

- Planejar a escalabilidade da rede.
- Utilizar protocolos adequados.
- Documentar configurações.
- Monitorar recursos dos equipamentos.
- Atualizar protocolos de segurança.

---

## Vantagens

- Alta escalabilidade.
- Melhor organização.
- Maior segurança.
- Melhor desempenho.

---

## Limitações

- Protocolos complexos exigem maior processamento.
- Virtualização pode adicionar latência.
- Equipamentos possuem limitações de hardware.

---

## Casos de Uso

- Datacenters
- Empresas
- Provedores de Internet
- Ambientes em Nuvem

---

## Erros Comuns

- Utilizar hubs em ambientes corporativos.
- Configurar protocolos inadequados.
- Não documentar a infraestrutura.
- Ignorar limites dos equipamentos.

---

## Checklist

- [ ] Entendo o Modelo OSI.
- [ ] Sei diferenciar TCP e UDP.
- [ ] Conheço OSPF e BGP.
- [ ] Sei quando utilizar Switches e Roteadores.
- [ ] Entendo o funcionamento do VXLAN.
- [ ] Conheço as tecnologias SD-WAN e SASE.

---

# 5. Glossário

| Conceito | Definição |
|----------|-----------|
| OSI | Modelo de referência de sete camadas. |
| TCP/IP | Modelo utilizado pela Internet. |
| Switch | Dispositivo da camada de enlace. |
| Hub | Repetidor de sinais. |
| Roteador | Equipamento responsável pelo encaminhamento entre redes. |
| TCP | Protocolo orientado à conexão. |
| UDP | Protocolo sem conexão. |
| BGP | Protocolo utilizado entre Sistemas Autônomos. |
| OSPF | Protocolo de roteamento interno. |
| VXLAN | Tecnologia de virtualização de redes. |
| SASE | Arquitetura que integra rede e segurança. |
| SD-WAN | Tecnologia de gerenciamento inteligente de WANs. |

---

# 6. Prompts Reutilizáveis

## Explicação

- Explique o Modelo OSI utilizando apenas os documentos enviados.
- Explique o funcionamento do TCP/IP.

## Comparação

- Compare OSPF e BGP.
- Compare Hub, Switch e Roteador.

## Revisão

- Faça um resumo dos protocolos de transporte.
- Resuma os principais conceitos de redes.

## Exercícios

- Gere cinco questões sobre Modelo OSI.
- Crie um exercício envolvendo roteamento.

## Casos de Uso

- Explique quando utilizar VXLAN.
- Em quais cenários utilizar SD-WAN?

## Flashcards

- Gere flashcards sobre protocolos.
- Gere flashcards sobre dispositivos de rede.

## Questões

- Elabore questões de nível universitário sobre protocolos.
- Crie perguntas de verdadeiro ou falso.

## Autoavaliação

- Faça um quiz baseado neste material.
- Corrija minhas respostas utilizando apenas os documentos enviados.

---

# 7. Referências

Os conteúdos apresentados neste README foram produzidos a partir dos documentos carregados no NotebookLM, destacando-se:

1. Instalador e Reparador de Redes de Computadores (IFPR)
2. IBM — O que é Rede de Computadores?
3. BGP vs OSPF — Catchpoint
4. VXLAN Networking Documentation
5. SolarWinds — What Are Network Protocols?

---
