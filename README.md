# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 01/03/2026
**Empresa:** Abstergo Industries
**Responsável:** João Dias

---

# Introdução

Este relatório apresenta o plano de implementação inicial de serviços em nuvem utilizando a plataforma **AWS (Amazon Web Services)** na empresa **Abstergo Industries**, uma distribuidora farmacêutica que atua como hub de distribuição para outras empresas do setor.

Atualmente, a empresa não possui infraestrutura em nuvem ou serviços gerenciados. O objetivo deste projeto é propor a adoção de **três serviços simples da AWS** que possam reduzir custos operacionais, melhorar a eficiência da infraestrutura e aumentar a escalabilidade das operações tecnológicas da empresa.

---

# Descrição do Projeto

O projeto foi dividido em três etapas, cada uma focada na implementação de um serviço AWS com potencial de redução de custos e melhoria operacional.

---

## Etapa 1: Armazenamento de Dados

**Ferramenta:** Amazon S3

**Foco da ferramenta:**
Armazenamento de arquivos e documentos corporativos em nuvem com alta disponibilidade e baixo custo.

**Caso de uso:**
A empresa atualmente mantém arquivos importantes, como documentos fiscais, relatórios logísticos, notas fiscais e registros de distribuição em servidores locais ou computadores internos.

Com a implementação do **Amazon S3**, esses arquivos poderão ser armazenados de forma centralizada na nuvem, com maior segurança, backup automático e redução da necessidade de servidores físicos internos.

**Principais vantagens:**

* Redução de custos com servidores físicos
* Backup automático e maior segurança de dados
* Alta durabilidade e disponibilidade
* Escalabilidade de armazenamento conforme necessidade

**Estimativa de economia:**
A manutenção de servidores locais para armazenamento pode custar entre **R$ 1.500 e R$ 3.000 por mês** (energia, manutenção e hardware).
Utilizando o **Amazon S3**, o custo médio para armazenar aproximadamente **1 TB de dados** seria cerca de **US$ 23/mês (aprox. R$ 115)**.

**Economia estimada:** entre **R$ 1.300 e R$ 2.800 por mês**.

---

## Etapa 2: Hospedagem de Sistemas Internos

**Ferramenta:** Amazon EC2

**Foco da ferramenta:**
Execução de servidores virtuais na nuvem para hospedar sistemas internos e aplicações da empresa.

**Caso de uso:**
A empresa pode utilizar instâncias do **Amazon EC2** para hospedar sistemas internos como controle de estoque, sistemas de pedidos e plataformas de gestão logística.

Isso elimina a necessidade de manutenção de servidores físicos locais e permite escalabilidade conforme o crescimento da empresa.

**Principais vantagens:**

* Redução de custos com hardware físico
* Escalabilidade sob demanda
* Maior confiabilidade da infraestrutura
* Facilidade de manutenção e atualização de sistemas

**Estimativa de economia:**
Um servidor físico corporativo pode custar em média **R$ 8.000 a R$ 15.000** de investimento inicial, além de custos mensais de energia e manutenção.

Uma instância básica no **Amazon EC2** pode custar aproximadamente **US$ 20 a US$ 40 por mês** (R$ 100 a R$ 200).

**Economia estimada anual:** cerca de **R$ 10.000 a R$ 18.000**, considerando hardware, manutenção e energia.

---

## Etapa 3: Monitoramento de Infraestrutura

**Ferramenta:** Amazon CloudWatch

**Foco da ferramenta:**
Monitoramento de desempenho, métricas e funcionamento dos serviços utilizados na infraestrutura.

**Caso de uso:**
Com o **Amazon CloudWatch**, a empresa poderá monitorar servidores, uso de recursos, armazenamento e desempenho das aplicações.

Isso permite identificar rapidamente problemas de desempenho, reduzir tempo de inatividade e otimizar o uso de recursos, evitando custos desnecessários.

**Principais vantagens:**

* Monitoramento em tempo real
* Alertas automáticos em caso de falhas
* Otimização do uso de recursos
* Redução de custos operacionais

**Estimativa de economia:**
Sem monitoramento adequado, falhas de infraestrutura podem gerar indisponibilidade de sistemas e perda de produtividade. Em empresas de logística e distribuição, uma hora de sistema parado pode representar **R$ 500 a R$ 2.000 em perdas operacionais**.

Com o uso do **Amazon CloudWatch**, problemas podem ser identificados rapidamente, reduzindo tempo de inatividade e custos operacionais.

**Economia potencial estimada:** até **R$ 3.000 mensais** em redução de falhas e otimização de recursos.

---

# Conclusão

A implementação dos serviços **Amazon S3**, **Amazon EC2** e **Amazon CloudWatch** na empresa **Abstergo Industries** permitirá a modernização da infraestrutura tecnológica, reduzindo custos com servidores físicos, melhorando a segurança de dados e aumentando a eficiência operacional.

Com base nas estimativas apresentadas, a empresa poderá alcançar uma **economia mensal aproximada entre R$ 3.000 e R$ 6.000**, além de reduzir riscos operacionais e aumentar a disponibilidade dos sistemas.

A adoção dessas ferramentas também permitirá maior escalabilidade para suportar o crescimento da empresa e facilitar a gestão dos sistemas internos. Recomenda-se a continuidade da adoção de soluções em nuvem e a avaliação de novos serviços que possam otimizar ainda mais os processos tecnológicos da organização.

---

# Anexos

* Documentação técnica dos serviços AWS utilizados
* Estimativa inicial de custos de infraestrutura em nuvem
* Plano inicial de migração para cloud

---

**Assinatura do Responsável pelo Projeto**

João Dias
