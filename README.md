# 🗄️ Configurando uma Instância de Banco de Dados na Azure (SQL Managed Instance)

Repositório de apoio criado durante o bootcamp **Microsoft 50 Anos – Computação em Nuvem com Azure (DIO)**, referente ao laboratório **"Configurando uma instância de Banco de Dados na Azure"**.

O objetivo deste repositório é reunir resumos, anotações e dicas práticas sobre o processo de criação de uma **Azure SQL Managed Instance**, servindo como material de apoio para estudos e futuras implementações.

📄 Artigo oficial usado como referência: [Início Rápido: criar Instância Gerenciada de SQL do Azure – Microsoft Learn](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/instance-create-quickstart?view=azuresql&tabs=azure-portal)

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

## ✅ Pré-requisitos

- Uma assinatura do Azure (neste lab foi usada a **Azure for Students**);
- Permissão de **SQL Managed Instance Contributor** na assinatura (ou, se a sub-rede já estiver delegada, apenas a permissão `Microsoft.Sql/managedInstances/write`);
- Opcionalmente, o módulo PowerShell `Az.Sql` ou a Azure CLI, caso prefira criar via linha de comando em vez do portal;
- Atenção às [regiões suportadas](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/resource-limits?view=azuresql#supported-regions) e aos [tipos de assinatura compatíveis](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/resource-limits?view=azuresql#supported-subscription-types).

---

## 🪜 Passo a passo executado

### 1. Acessar o Azure SQL Hub

No portal do Azure, acesse `aka.ms/azuresqlhub` (ou pesquise **Azure SQL**) → **SQL managed instances** → **+ Criar** → **SQL managed instance**.

![Painel de SQL managed instances sem nenhuma instância criada](images/01-lista-instancias-vazia.png)

### 2. Aba "Básico"

Preenchidos os campos obrigatórios mínimos para provisionar a instância:

| Campo | Valor usado no lab |
|---|---|
| Assinatura | Azure for Students |
| Grupo de recursos | Novo grupo de recursos dedicado ao lab |
| Nome da instância gerenciada | `mybd-lab3` |
| Região | Chile Central |
| Pertence a um pool de instâncias? | Não |
| Método de autenticação | Autenticação do SQL |
| Logon de administrador | `azuregafarias` |
| Senha | Senha forte (mín. 16 caracteres, atendendo aos requisitos de complexidade) |

![Tela de preenchimento da aba Básico na criação da instância](images/02-criar-instancia-basico.png)

> 💡 **Dica:** evite usar `serveradmin` como nome de login — é uma role reservada no nível de servidor e o Azure recusa a criação.

### 3. Computação + armazenamento

Em **Detalhes da instância gerenciada → Configurar instância gerenciada**, foi definida a seguinte configuração:

- **Camada de serviço:** Uso Geral (General Purpose) — atende à maioria das cargas de trabalho de produção e é a opção padrão;
- **Geração de hardware:** Série Standard (Gen5);
- **vCores:** 8 (padrão sugerido pelo guia);
- **Armazenamento:** 128–256 GB, conforme o tamanho de dados esperado;
- **Licenciamento do SQL Server:** Pagamento Conforme o Uso (*Pay-as-you-go*);
- **Redundância do armazenamento de backup:** avaliar entre geo-redundante (padrão/recomendado), zonal ou local, considerando custo x residência de dados.

### 4. Revisar + criar

Antes de confirmar, o portal exibe uma **estimativa de custo mensal**, separada por computação, armazenamento e descontos aplicáveis — importante para não ter surpresas na fatura, principalmente em assinaturas com créditos limitados como a *Azure for Students*.

![Página de revisão com estimativa de custos mensais](images/03-revisar-criar-estimativa-custo.png)

### 5. Implantação em andamento

Após corrigir o grupo de recursos e recriar a instância, a implantação (`Microsoft.SQLManagedInstance.createManagedDatabase`) ficou em andamento por um tempo — a criação de uma Managed Instance é uma operação de infraestrutura completa (não é uma simples VM), podendo levar de alguns minutos a algumas horas.

![Implantação em andamento no painel de notificações do Azure](images/04-implantacao-em-andamento.png)

### 6. Implantação concluída

![Implantação concluída com sucesso](images/05-implantacao-concluida.png)

### 7. Visão geral da instância criada

Com a implantação concluída, a instância `mybd-lab3` ficou com status **Online**, pronta para uso, e o portal exibiu suas informações principais: grupo de recursos, host, região, assinatura, camada de preços e rede virtual associada.

![Visão geral da instância gerenciada SQL criada e online](images/06-visao-geral-instancia-criada.png)

---

## 🔑 Recuperando os detalhes de conexão

Na aba **Visão geral** da instância, o campo **Host** apresenta o FQDN (nome de domínio totalmente qualificado) usado para conexão via SSMS, Azure Data Studio ou aplicações:

```
<nome-da-instancia>.<identificador>.database.windows.net
```

Use o botão de copiar ao lado do campo **Host** para copiar o endereço completo.

---

## 📦 Próximos passos possíveis

- Criar um banco de dados dentro da instância (**+ Novo banco de dados** na visão geral);
- Revisar as configurações de rede geradas automaticamente (Tabela de Rotas e Network Security Group) no grupo de recursos;
- Conectar uma aplicação ou o SSMS à instância usando o host copiado;
- Configurar backups, ordenação (*collation*), fuso horário e política de atualização conforme a necessidade do projeto.

---

## 📝 Anotações e dicas gerais

- **Ponto de extremidade público desabilitado é o padrão** — a instância só é acessível dentro da rede virtual/rede corporativa, a não ser que você habilite explicitamente o acesso público (não recomendado para produção).
- **A criação de uma Managed Instance não é instantânea** — diferente de um Azure SQL Database (single database), que sobe em segundos, uma Managed Instance provisiona um cluster de infraestrutura completo por trás, o que justifica o tempo de espera maior.
- **Cuidado com o custo estimado** antes de clicar em "Criar" — a camada Uso Geral com 8 vCores tem um custo mensal considerável; em ambientes de estudo, prefira menos vCores ou desligue/exclua o recurso assim que terminar os testes.
- Utilize sempre a autenticação do **Microsoft Entra ID** em ambientes reais/produtivos; a autenticação SQL usada neste lab é apenas para fins didáticos e de rapidez.

---

## 📚 Referências

- [Início Rápido: criar Instância Gerenciada de SQL do Azure (Microsoft Learn)](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/instance-create-quickstart?view=azuresql&tabs=azure-portal)
- [Visão geral do Azure SQL Managed Instance](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview)
- [Limites de recursos da Managed Instance](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/resource-limits)
- [Experimente o Azure SQL Managed Instance gratuitamente (720 horas de vCore)](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/free-offer)

---

## 🖼️ Créditos das imagens

Todas as capturas de tela presentes neste repositório (pasta [`images/`](images)) foram feitas durante a execução prática deste laboratório, diretamente no portal do Azure.

---

**Autor:** Gabriel · **Curso:** Ciência da Computação — Faculdade Impacta de Tecnologia
**Bootcamp:** Microsoft 50 Anos – Computação em Nuvem com Azure (DIO)
