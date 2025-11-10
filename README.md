# 💼 Empreenda Fácil - Sistema de Análise de Abertura de Empresas

## 📋 Sobre o Projeto

**Empreenda Fácil** é uma aplicação web profissional e completa para auxiliar empreendedores na análise e planejamento de abertura de empresas. O sistema oferece cálculos automáticos, análise de viabilidade, e relatórios detalhados.

## ✨ Funcionalidades

### 🎯 Principais Recursos

- **6 Abas Organizadas**: Navegação intuitiva por diferentes etapas do processo
- **Busca Inteligente de CNAEs**: Sistema de busca por palavras-chave
- **Cálculo Automático de Custos**: Ajustado por região (27 estados brasileiros)
- **Equipamentos por Ramo**: Lista automática de equipamentos necessários
- **Análise de Funcionários**: Cálculo detalhado com salários, encargos e benefícios
- **Gráficos Interativos**: Visualização de custos iniciais e mensais
- **Exportação**: PDF e envio por e-mail
- **Salvamento Automático**: LocalStorage para não perder dados

### 📊 Detalhamento por Aba

#### 1. 📋 Dados da Empresa
- Nome da empresa
- Ramo de atividade (15 opções)
- Localização (estado e cidade)
- Capital inicial
- Número de sócios e funcionários
- Faturamento previsto
- Descrição do negócio

#### 2. 🏷️ CNAEs
- Busca de CNAE principal
- Até 4 CNAEs secundários
- Database com 22+ CNAEs pré-cadastrados
- Sugestões inteligentes por palavras-chave

#### 3. 💰 Custos de Abertura
- 8 custos base calculados:
  - Registro na Junta Comercial
  - Alvará de Funcionamento
  - Licença Sanitária
  - Corpo de Bombeiros
  - IPTU e Taxas
  - Contabilidade (3 meses)
  - Registro de Marca
  - Impressão de Documentos
- Ajuste automático por estado (multiplicador regional)

#### 4. 👥 Funcionários
- Cálculo individual por funcionário:
  - Salário base
  - INSS Patronal (20%)
  - FGTS (8%)
  - Vale Transporte
  - Vale Alimentação
- Totalizadores automáticos

#### 5. 🛠️ Equipamentos
- Listas personalizadas por ramo (15 ramos)
- Faixa de preço e preço médio
- Ajuste regional de preços
- Total de investimento em equipamentos

#### 6. 📊 Análise Final
- Resumo executivo
- Gráficos de pizza e barras
- Investimento total necessário
- Análise de viabilidade
- Próximos passos recomendados
- Exportação e envio

## 🏗️ Estrutura do Projeto

```
empreenda-facil/
├── public/
│   └── index.html              # Página principal
├── src/
│   ├── components/
│   │   ├── TabNavigation.js    # Navegação entre abas
│   │   ├── AllTabs.js          # Componentes das abas 1-3
│   │   └── RemainingTabs.js    # Componentes das abas 4-6
│   ├── pages/
│   │   └── app.js              # Aplicação principal
│   ├── styles/
│   │   ├── main.css            # Estilos base
│   │   ├── tabs.css            # Estilos das abas
│   │   └── components.css      # Estilos dos componentes
│   └── utils/
│       ├── api.js              # Dados e funções de API
│       └── state.js            # Gerenciamento de estado
└── README.md                   # Este arquivo
```

## 🚀 Como Usar

### Instalação Rápida

1. **Baixe o projeto**
2. **Abra o arquivo** `public/index.html` em um navegador moderno
3. **Pronto!** Não precisa de servidor web

### Uso em Rede Local

Para usar em uma rede local (trabalho de escola):

```bash
# Método 1: Python (se tiver instalado)
cd empreenda-facil/public
python -m http.server 8000

# Método 2: Node.js (se tiver instalado)
npx http-server public -p 8000

# Método 3: PHP (se tiver instalado)
php -S localhost:8000 -t public
```

Depois acesse em qualquer computador da rede:
```
http://[IP-DO-SERVIDOR]:8000
```

## 📖 Guia de Uso

### Passo a Passo

1. **Aba 1 - Dados da Empresa**
   - Preencha todos os campos obrigatórios (*)
   - Selecione o estado para ajuste de preços

2. **Aba 2 - CNAEs**
   - Digite palavras-chave na busca do CNAE principal
   - Selecione o CNAE que melhor descreve seu negócio
   - Adicione CNAEs secundários se necessário

3. **Aba 3 - Custos**
   - Clique em "Buscar Custos da Região"
   - Veja os custos ajustados para seu estado

4. **Aba 4 - Funcionários**
   - Os custos são calculados automaticamente
   - Baseado no número informado na Aba 1

5. **Aba 5 - Equipamentos**
   - Lista automática baseada no ramo escolhido
   - Preços ajustados para sua região

6. **Aba 6 - Análise Final**
   - Veja o resumo completo
   - Analise os gráficos
   - Exporte para PDF ou envie por e-mail

## 💾 Dados Incluídos

### Ramos de Atividade (15)
- Restaurante
- Cafeteria
- Lanchonete
- Padaria
- Supermercado
- Loja de Roupas
- Salão de Beleza
- Academia
- Farmácia
- Pet Shop
- Oficina Mecânica
- Lava-Jato
- Mercadinho
- Barbearia
- Pizzaria

### CNAEs (22+)
Database completo com códigos e descrições oficiais

### Estados (27)
Todos os estados brasileiros com multiplicadores regionais de custo

## 🎨 Tecnologias Utilizadas

- **HTML5**: Estrutura semântica
- **CSS3**: Estilização moderna
- **Tailwind CSS**: Framework CSS utility-first
- **JavaScript ES6+**: Módulos e classes
- **Chart.js**: Gráficos interativos
- **LocalStorage**: Persistência de dados

## 🔧 Configuração Avançada

### Personalizar Custos

Edite o arquivo `src/utils/api.js`:

```javascript
custosBase: {
    'Registro na Junta Comercial': { min: 300, max: 800 },
    // ... adicione ou edite custos
}
```

### Adicionar Novos Ramos

No arquivo `src/utils/api.js`:

```javascript
equipamentos: {
    'novo-ramo': [
        { nome: 'Equipamento 1', precoMin: 1000, precoMax: 2000 },
        // ...
    ]
}
```

### Adicionar CNAEs

No arquivo `src/utils/api.js`:

```javascript
cnaes: [
    { 
        codigo: '1234-5/67', 
        descricao: 'Descrição da atividade', 
        palavrasChave: 'palavra1 palavra2 palavra3'
    },
    // ...
]
```

## 📊 Multiplicadores Regionais

| Região | Multiplicador | Estados |
|--------|---------------|---------|
| Sudeste (SP, RJ) | 1.15 - 1.20 | Custos mais altos |
| Sul (PR, SC, RS) | 1.00 - 1.10 | Custos médios |
| Centro-Oeste | 0.95 - 1.15 | Variável |
| Nordeste | 0.85 - 0.90 | Custos mais baixos |
| Norte | 0.80 - 0.95 | Custos mais baixos |

## 🎓 Projeto Escolar

Este projeto é ideal para:
- Trabalhos de empreendedorismo
- Apresentações de plano de negócios
- Análise de viabilidade empresarial
- Educação financeira

## 📝 Licença

Este projeto é de código aberto e pode ser usado livremente para fins educacionais.

## 🤝 Contribuições

Sugestões de melhorias:
1. Integração com APIs reais de CNAEs
2. Backend para envio real de e-mails
3. Geração de PDF profissional
4. Mais ramos de atividade
5. Calculadora de ponto de equilíbrio
6. Projeção de fluxo de caixa

## 📞 Suporte

Para dúvidas ou problemas:
1. Verifique o console do navegador (F12)
2. Limpe o cache do navegador
3. Teste em outro navegador
4. Verifique se todos os arquivos estão presentes

## ✅ Checklist de Funcionalidades

- [x] Sistema de navegação por abas
- [x] Busca de CNAEs
- [x] Cálculo de custos regionais
- [x] Listagem de equipamentos
- [x] Cálculo de funcionários
- [x] Gráficos interativos
- [x] Análise de viabilidade
- [x] Exportação de dados
- [x] Salvamento automático
- [x] Design responsivo

## 🎯 Roadmap Futuro

- [ ] Modo escuro
- [ ] Impressão otimizada
- [ ] Comparação de cenários
- [ ] Histórico de análises
- [ ] Compartilhamento social
- [ ] Integração com Google Drive
- [ ] App mobile (PWA)

---

**Versão**: 1.0.0  
**Última Atualização**: 2025  
**Desenvolvido para**: Trabalho Escolar

💼 **Empreenda Fácil** - Transformando ideias em realidade!
