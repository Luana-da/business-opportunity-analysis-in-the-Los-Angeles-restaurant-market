# Análise do Mercado de Restaurantes em Los Angeles

## 📋 Descrição do Projeto

Este projeto realiza uma análise exploratória de dados completa sobre o mercado de restaurantes em Los Angeles. O objetivo principal é identificar oportunidades de negócio, com foco especial na viabilidade de um conceito inovador: um **café com serviço de garçons robôs**.

## 🎯 Objetivos

1. Investigar a composição do mercado de restaurantes em LA
2. Analisar a proporção de estabelecimentos de rede versus independentes
3. Determinar características típicas de estabelecimentos de rede
4. Examinar a distribuição de assentos por tipo de estabelecimento
5. Identificar as ruas com maior concentração de restaurantes
6. Avaliar a viabilidade de um conceito inovador no mercado local

## 📊 Estrutura do Análise

### Passo 1: Carregamento e Preparação de Dados
- Importação do dataset `rest_data_us_upd.csv`
- Limpeza de dados duplicados (por nome e endereço)
- Remoção de registros com informações incompletas
- Padronização de texto (conversão para minúsculas e remoção de espaços)

### Passo 2: Análise de Dados

#### 2.1 Proporção de Tipos de Estabelecimentos
- Análise da distribuição entre restaurantes, fast foods, cafés, bakeries e outros
- Visualização em gráfico de barras
- Conclusão: Restaurantes dominam o mercado, seguidos de fast foods

#### 2.2 Estabelecimentos de Rede vs Independentes
- Análise da proporção de negócios de rede versus independentes
- Resultado: Mais de 60% dos estabelecimentos são independentes
- Implicação: Mercado fragmentado e aberto à diferenciação

#### 2.3 Tipos de Estabelecimentos de Rede
- Investigação sobre quais tipos de negócio são mais comuns em redes
- Análise de padrões de padronização

#### 2.4 Análise de Capacidade por Tipo
- Cálculo do número médio de assentos por tipo de estabelecimento
- Identificação do restaurante como tipo com maior capacidade média
- Observação: Cafés e bakeries tendem a ser mais compactos para maior rotatividade

#### 2.5 Distribuição Geográfica
- Identificação das 10 ruas com maior concentração de restaurantes
- Contagem de ruas com apenas um restaurante
- Análise da distribuição de tamanhos nestas ruas

#### 2.6 Análise de Tendências
- Estudo da distribuição de assentos em ruas de alta concentração
- Identificação de padrões de tamanho típico (mediana entre 20-60 assentos)

## 💡 Principais Insights

### Mercado Fragmentado
- 60%+ dos estabelecimentos são independentes
- Mercado aberto a conceitos inovadores e diferenciação

### Tipos Ideais para Rede
- Cafés e restaurantes fast-casual apresentam melhor potencial
- Maior compatibilidade com padronização
- Operação baseada em fluxo constante de clientes

### Tamanho Ideal
- Faixa ideal: **20 a 60 assentos**
- Baseado na mediana observada em ruas concorridas
- Maximiza rotatividade e giro de mesas

### Viabilidade de Café com Garçons Robôs
O conceito é **altamente viável** por:
1. **Compatibilidade operacional**: Cafés têm processos simples e padronizáveis
2. **Diferencial competitivo**: Automação de atendimento mantém atratividade além do "efeito novidade"
3. **Eficiência operacional**: Reduz dependência de mão de obra especializada
4. **Alinhamento com mercado**: Ideal para estabelecimento pequeno/médio com foco em rotatividade

## 🛠️ Tecnologias Utilizadas

- **Python**: Linguagem de programação principal
- **Pandas**: Manipulação e análise de dados
- **Matplotlib**: Visualização de dados
- **Jupyter Notebook**: Ambiente de análise interativa

## 📁 Arquivos do Projeto

- `notebook.ipynb`: Notebook Jupyter com toda a análise
- `rest_data_us_upd.csv`: Dataset com informações de restaurantes em LA
- `README.md`: Este arquivo

## 📈 Visualizações Geradas

O notebook inclui os seguintes gráficos:
1. Proporção de tipos de estabelecimentos (gráfico de barras)
2. Proporção de redes vs independentes (gráfico de barras)
3. Tipos típicos de estabelecimentos em redes (gráfico de barras)
4. Número médio de assentos por tipo (gráfico de barras)
5. Top 10 ruas com mais restaurantes (gráfico de barras horizontal)
6. Distribuição de assentos em ruas de alta concentração (box plot)

## 📝 Recomendações Finais

### Tipo de Estabelecimento Recomendado
**Café ou Restaurante de Serviço Rápido** com foco em:
- Operação simplificada
- Serviço rápido e eficiente
- Base de clientes com rotatividade alta

### Inovação Proposta
**Café com Garçons Robôs**
- Transforma eficiência operacional em diferencial competitivo
- Mantém atratividade mesmo após o efeito inicial de novidade
- Compatível com mercado local

### Configuração Ideal
- **Número de assentos**: 20 a 60
- **Localização**: Ruas com alta concentração de restaurantes
- **Modelo de negócio**: Preferencialmente como negócio independente ou início de rede

## 🚀 Como Usar

1. Certifique-se de ter Python, Pandas e Matplotlib instalados
2. Abra o arquivo `notebook.ipynb` em um Jupyter Notebook ou ambiente compatível
3. Execute as células sequencialmente para reproduzir a análise
4. Ajuste o caminho do dataset conforme necessário

## 📚 Conclusão

Este projeto demonstra que o mercado de restaurantes em Los Angeles oferece excelentes oportunidades para negócios inovadores. A combinação de um mercado fragmentado (maioria independente) com a identificação de um nicho específico (cafés e fast-casual pequenos/médios) cria as condições ideais para o desenvolvimento de um conceito diferenciado como um café automatizado com garçons robôs.
