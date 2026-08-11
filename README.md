# 🗄️ Configurando uma Instância de Banco de Dados na Azure (SQL Managed Instance)

Este repositório documenta o laboratório **"Configurando uma instância de Banco de Dados na Azure"**, feito por mim durante o bootcamp **Microsoft 50 Anos – Computação em Nuvem com Azure (DIO)**.

Aqui estão as anotações, decisões e prints que fiz durante a criação de uma **Azure SQL Managed Instance** do zero, direto no portal do Azure — não é uma tradução do material oficial, e sim o registro do que eu de fato configurei, incluindo os ajustes e correções que precisei fazer no caminho (como o problema com o grupo de recursos, comentado mais abaixo).

---

## 🎯 Objetivo do laboratório

Praticar o processo de configuração de uma instância de Banco de Dados na plataforma Microsoft Azure, criando do zero uma **Instância Gerenciada de SQL do Azure (Azure SQL Managed Instance)** via portal, entendendo os principais parâmetros de rede, computação, armazenamento e autenticação envolvidos.

---

## 🧰 O que é o Azure SQL Managed Instance?

É um serviço de banco de dados totalmente gerenciado (PaaS) que combina a maior compatibilidade com o mecanismo do SQL Server local com todos os benefícios de uma plataforma gerenciada e sempre atualizada — patching automático, backups automatizados, alta disponibilidade e escalabilidade, sem a necessidade de administrar a infraestrutura por baixo.

Principais vantagens em relação a uma VM com SQL Server "na mão":

- Backups automáticos e restauração point-in-time nativos;
- Alta disponibilidade integrada;
- Atualizações e patches gerenciados pela Microsoft;
- Compatibilidade quase total com instâncias on-premises (facilita migrações via *lift-and-shift*).

---

## ✅ Pré-requisitos que usei

- Uma assinatura do Azure (usei a **Azure for Students**);
- Permissão de **SQL Managed Instance Contributor** na assinatura;
- Atenção às regiões suportadas e aos tipos de assinatura compatíveis — precisei confirmar isso antes de escolher a região.

---

## 🪜 Passo a passo que segui

### 1. Acessar o Azure SQL Hub

No portal do Azure, acessei `aka.ms/azuresqlhub` (também dá pra pesquisar **Azure SQL**) → **SQL managed instances** → **+ Criar** → **SQL managed instance**.

[![Painel de SQL managed instances sem nenhuma instância criada](https://github.com/devbiel12/resumo-lab-bd/raw/main/images/01-lista-instancias-vazia.png)](/devbiel12/resumo-lab-bd/blob/main/images/01-lista-instancias-vazia.png)

### 2. Aba "Básico"

Preenchi os campos obrigatórios mínimos para provisionar a instância:

| Campo                             | Valor usado no lab                                                         |
| --------------------------------- | -------------------------------------------------------------------------- |
| Assinatura                        | Azure for Students                                                         |
| Grupo de recursos                 | Novo grupo de recursos dedicado ao lab                                     |
| Nome da instância gerenciada      | `mybd-lab3`                                                                |
| Região                            | Chile Central                                                              |
| Pertence a um pool de instâncias? | Não                                                                        |
| Método de autenticação            | Autenticação do SQL                                                        |
| Logon de administrador            | `azuregafarias`                                                            |
| Senha                             | Senha forte (mín. 16 caracteres, atendendo aos requisitos de complexidade) |

[![Tela de preenchimento da aba Básico na criação da instância](https://github.com/devbiel12/resumo-lab-bd/raw/main/images/02-criar-instancia-basico.png)](/devbiel12/resumo-lab-bd/blob/main/images/02-criar-instancia-basico.png)

> 💡 **Dica que aprendi na prática:** tentei usar `serveradmin` como nome de login e o Azure recusou — é uma role reservada no nível de servidor. Fica o aviso pra quem for repetir o lab.

### 3. Computação + armazenamento

Em **Detalhes da instância gerenciada → Configurar instância gerenciada**, defini:

- **Camada de serviço:** Uso Geral (General Purpose) — atende à maioria das cargas de trabalho de produção e é a opção padrão;
- **Geração de hardware:** Série Standard (Gen5);
- **vCores:** 8 (padrão sugerido pelo guia);
- **Armazenamento:** 128–256 GB, conforme o tamanho de dados esperado;
- **Licenciamento do SQL Server:** Pagamento Conforme o Uso (*Pay-as-you-go*);
- **Redundância do armazenamento de backup:** geo-redundante (padrão), avaliando o trade-off entre custo e residência de dados.

### 4. Revisar + criar

Antes de confirmar, o portal mostrou a **estimativa de custo mensal**, separada por computação, armazenamento e descontos aplicáveis. Isso foi importante pra eu não ter surpresa na fatura, já que estou usando uma assinatura com créditos limitados (*Azure for Students*).

[![Página de revisão com estimativa de custos mensais](https://github.com/devbiel12/resumo-lab-bd/raw/main/images/03-revisar-criar-estimativa-custo.png)](/devbiel12/resumo-lab-bd/blob/main/images/03-revisar-criar-estimativa-custo.png)

### 5. Implantação em andamento

Depois de corrigir o grupo de recursos e recriar a instância, a implantação (`Microsoft.SQLManagedInstance.createManagedDatabase`) ficou em andamento por um bom tempo. Diferente do que eu esperava de uma "VM comum", a criação de uma Managed Instance envolve provisionar uma infraestrutura completa por trás — então o tempo de espera mais longo faz sentido.

[![Implantação em andamento no painel de notificações do Azure](https://github.com/devbiel12/resumo-lab-bd/raw/main/images/04-implantacao-em-andamento.png)](/devbiel12/resumo-lab-bd/blob/main/images/04-implantacao-em-andamento.png)

### 6. Implantação concluída

[![Implantação concluída com sucesso](https://github.com/devbiel12/resumo-lab-bd/raw/main/images/05-implantacao-concluida.png)](/devbiel12/resumo-lab-bd/blob/main/images/05-implantacao-concluida.png)

### 7. Visão geral da instância criada

Com a implantação concluída, a instância `mybd-lab3` ficou com status **Online**, pronta para uso. O portal exibiu as informações principais: grupo de recursos, host, região, assinatura, camada de preços e rede virtual associada.

[![Visão geral da instância gerenciada SQL criada e online](https://github.com/devbiel12/resumo-lab-bd/raw/main/images/06-visao-geral-instancia-criada.png)](/devbiel12/resumo-lab-bd/blob/main/images/06-visao-geral-instancia-criada.png)

---

## 🔑 Recuperando os detalhes de conexão

Na aba **Visão geral** da instância, o campo **Host** apresenta o FQDN (nome de domínio totalmente qualificado) usado para conexão via SSMS, Azure Data Studio ou aplicações:

```
<nome-da-instancia>.<identificador>.database.windows.net
```

Usei o botão de copiar ao lado do campo **Host** para pegar o endereço completo.

---

## 📝 O que aprendi / anotações do lab

- **Ponto de extremidade público desabilitado é o padrão** — a instância só é acessível dentro da rede virtual/rede corporativa, a não ser que eu habilite explicitamente o acesso público (não recomendado para produção).
- **A criação de uma Managed Instance não é instantânea** — diferente de um Azure SQL Database (single database), que sobe em segundos, uma Managed Instance provisiona um cluster de infraestrutura completo por trás, o que explica o tempo de espera maior que tive.
- **Cuidado com o custo estimado** antes de clicar em "Criar" — a camada Uso Geral com 8 vCores tem um custo mensal considerável; em ambientes de estudo como o meu, vale considerar menos vCores ou excluir o recurso assim que terminar os testes.
- Percebi que o ideal em ambientes reais/produtivos é usar a autenticação do **Microsoft Entra ID**; usei a autenticação SQL neste lab apenas para fins didáticos e por ser mais rápida de configurar.
- O erro com o nome de login `serveradmin` foi o principal obstáculo que enfrentei — vale a pena documentar isso pra quem for repetir o processo.

---

## 📚 Material de apoio usado

Usei como referência o artigo abaixo para entender melhor alguns parâmetros antes de configurar a instância, mas todos os passos, capturas de tela e decisões documentados aqui foram feitos por mim, na prática:

- [Início Rápido: criar Instância Gerenciada de SQL do Azure (Microsoft Learn)](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/instance-create-quickstart?view=azuresql&tabs=azure-portal)
- [Visão geral do Azure SQL Managed Instance](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview)
- [Limites de recursos da Managed Instance](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/resource-limits)
- [Experimente o Azure SQL Managed Instance gratuitamente (720 horas de vCore)](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/free-offer)

---

## 🖼️ Créditos das imagens

Todas as capturas de tela deste repositório (pasta [`images/`](https://github.com/devbiel12/resumo-lab-bd/blob/main/images)) foram feitas por mim durante a execução prática deste laboratório, diretamente no portal do Azure.

---

**Autor:** Gabriel · **Curso:** Ciência da Computação — Faculdade Impacta de Tecnologia
**Bootcamp:** Microsoft 50 Anos – Computação em Nuvem com Azure (DIO)
