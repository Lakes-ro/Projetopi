# 🎯 FLUXO DO SISTEMA EMPREENDA FÁCIL

## 📊 Arquitetura do Sistema

```
┌─────────────────────────────────────────────────────────────┐
│                     NAVEGADOR DO USUÁRIO                     │
│                       (Chrome/Edge)                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      index.html (PUBLIC)                     │
│  • Estrutura HTML                                           │
│  • Imports dos scripts                                      │
│  • Container das abas                                       │
└─────────────────────────────────────────────────────────────┘
                              │
                ┌─────────────┴──────────────┐
                │                            │
                ▼                            ▼
┌─────────────────────────┐    ┌────────────────────────────┐
│    ESTILOS (CSS)        │    │   JAVASCRIPT MODULES       │
│  • main.css             │    │  • app.js (principal)      │
│  • tabs.css             │    │  • TabNavigation.js        │
│  • components.css       │    │  • AllTabs.js              │
└─────────────────────────┘    │  • RemainingTabs.js        │
                               │  • state.js                │
                               │  • api.js                  │
                               └────────────────────────────┘
```

---

## 🔄 Fluxo de Dados

```
┌──────────────┐
│   USUÁRIO    │
│  preenche    │
│  formulário  │
└──────┬───────┘
       │
       ▼
┌──────────────────────────────────┐
│     STATE MANAGER (state.js)     │
│  • Armazena todos os dados       │
│  • Sincroniza com LocalStorage   │
│  • Notifica componentes          │
└──────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────┐
│       API MODULE (api.js)        │
│  • Busca CNAEs                   │
│  • Calcula custos                │
│  • Retorna equipamentos          │
│  • Calcula funcionários          │
└──────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────┐
│   COMPONENTES DAS ABAS           │
│  • Renderizam interface          │
│  • Atualizam dados               │
│  • Geram gráficos                │
└──────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────┐
│     ANÁLISE FINAL                │
│  • Resumo executivo              │
│  • Gráficos Chart.js             │
│  • Exportação                    │
└──────────────────────────────────┘
```

---

## 📋 Fluxo do Usuário (Passo a Passo)

```
INÍCIO
  │
  ▼
┌─────────────────────────────────┐
│  ABA 1: DADOS DA EMPRESA        │
│  ✓ Nome, ramo, localização      │
│  ✓ Capital, sócios, funcionários│
│  ✓ Faturamento previsto         │
└─────────────┬───────────────────┘
              │ [Próximo]
              ▼
┌─────────────────────────────────┐
│  ABA 2: CNAEs                   │
│  ✓ Buscar CNAE principal        │
│  ✓ Adicionar CNAEs secundários  │
│  ✓ Até 4 atividades extras      │
└─────────────┬───────────────────┘
              │ [Próximo]
              ▼
┌─────────────────────────────────┐
│  ABA 3: CUSTOS DE ABERTURA      │
│  🔍 Clicar "Buscar Custos"      │
│  ✓ 8 tipos de custos            │
│  ✓ Ajustado por região          │
│  ✓ Ver total                    │
└─────────────┬───────────────────┘
              │ [Próximo]
              ▼
┌─────────────────────────────────┐
│  ABA 4: FUNCIONÁRIOS            │
│  ✓ Cálculo automático           │
│  ✓ Salário + encargos           │
│  ✓ Total mensal                 │
└─────────────┬───────────────────┘
              │ [Próximo]
              ▼
┌─────────────────────────────────┐
│  ABA 5: EQUIPAMENTOS            │
│  ✓ Lista por ramo               │
│  ✓ Preços médios                │
│  ✓ Total de equipamentos        │
└─────────────┬───────────────────┘
              │ [Ver Análise]
              ▼
┌─────────────────────────────────┐
│  ABA 6: ANÁLISE FINAL           │
│  📊 Gráficos                    │
│  💰 Investimento total          │
│  ✅ Análise de viabilidade      │
│  📄 Exportar PDF                │
│  📧 Enviar por e-mail           │
└─────────────────────────────────┘
  │
  ▼
FIM
```

---

## 🗂️ Organização dos Arquivos

```
empreenda-facil/
│
├── 📁 public/              ← INTERFACE DO USUÁRIO
│   └── index.html          ← Página principal
│
├── 📁 src/
│   │
│   ├── 📁 components/      ← COMPONENTES VISUAIS
│   │   ├── TabNavigation.js   • Sistema de abas
│   │   ├── AllTabs.js         • Abas 1, 2, 3
│   │   └── RemainingTabs.js   • Abas 4, 5, 6
│   │
│   ├── 📁 pages/           ← LÓGICA PRINCIPAL
│   │   └── app.js             • Coordena tudo
│   │                          • Exportação
│   │                          • E-mail
│   │
│   ├── 📁 styles/          ← VISUAL
│   │   ├── main.css           • Estilos gerais
│   │   ├── tabs.css           • Navegação
│   │   └── components.css     • Componentes
│   │
│   └── 📁 utils/           ← DADOS E FUNÇÕES
│       ├── api.js             • CNAEs, custos, equipamentos
│       └── state.js           • Gerenciamento de estado
│
└── 📄 Documentação
    ├── README.md           • Documentação completa
    ├── INICIO-RAPIDO.md    • Guia rápido
    └── LEIA-ME-PRIMEIRO.md • Instruções iniciais
```

---

## 🎨 Interação entre Componentes

```
         ┌──────────────┐
         │    APP.JS    │ ◄─── Orquestrador principal
         └───────┬──────┘
                 │
      ┌──────────┼──────────┐
      │          │          │
      ▼          ▼          ▼
┌──────────┐ ┌────────┐ ┌──────────┐
│ STATE.JS │ │ API.JS │ │  TABS    │
└────┬─────┘ └───┬────┘ └────┬─────┘
     │           │           │
     │  Armazena │  Processa │  Renderiza
     │   dados   │   dados   │  interface
     │           │           │
     └───────────┴───────────┘
              │
              ▼
        ┌──────────┐
        │ USUÁRIO  │
        └──────────┘
```

---

## 💾 Persistência de Dados

```
USUÁRIO PREENCHE
      │
      ▼
ESTADO ATUALIZADO (state.js)
      │
      ▼
SALVA NO LocalStorage automaticamente
      │
      ▼
CARREGA AO ABRIR NOVAMENTE
      │
      ▼
DADOS PRESERVADOS
```

**Nota**: Os dados ficam salvos no navegador até limpar o cache.

---

## 🔄 Ciclo de Atualização

```
1. USUÁRIO ALTERA DADO
        │
        ▼
2. EVENT LISTENER DETECTA
        │
        ▼
3. STATE MANAGER ATUALIZA
        │
        ▼
4. NOTIFICA COMPONENTES
        │
        ▼
5. COMPONENTES RE-RENDERIZAM
        │
        ▼
6. INTERFACE ATUALIZADA
```

---

## 🎯 Pontos de Integração

### Entrada de Dados:
- 📝 Formulários (inputs, selects, textareas)
- 🔍 Sistema de busca (CNAEs)
- 🖱️ Botões de ação

### Processamento:
- 🧮 Cálculos (custos, funcionários)
- 🔍 Buscas (CNAEs, equipamentos)
- 💰 Ajustes regionais

### Saída de Dados:
- 📊 Gráficos (Chart.js)
- 📄 Relatórios (texto/PDF)
- 💾 Salvamento (LocalStorage)
- 📧 E-mail (simulado)

---

## 🚀 Ordem de Execução

```
1. Navegador carrega index.html
        ↓
2. HTML carrega arquivos CSS
        ↓
3. HTML carrega módulos JS
        ↓
4. app.js inicializa
        ↓
5. StateManager carrega dados salvos
        ↓
6. TabNavigation renderiza abas
        ↓
7. Componentes renderizam conteúdo
        ↓
8. Sistema pronto para uso!
```

---

## 🎓 Fluxo de uma Ação Completa

**Exemplo**: Usuário busca um CNAE

```
1. Usuário digita "restaurante"
        ↓
2. Input dispara evento 'input'
        ↓
3. Função buscarCNAE() é chamada
        ↓
4. api.js busca no database
        ↓
5. Retorna resultados filtrados
        ↓
6. Componente renderiza sugestões
        ↓
7. Usuário clica em uma sugestão
        ↓
8. selecionarCNAE() é chamada
        ↓
9. StateManager atualiza estado
        ↓
10. LocalStorage salva automaticamente
        ↓
11. Componente re-renderiza com CNAE selecionado
        ↓
12. Interface mostra CNAE escolhido
```

---

## 📊 Estatísticas do Sistema

```
ARQUIVOS TOTAIS: 10+
LINHAS DE CÓDIGO: 2000+
FUNÇÕES: 50+
COMPONENTES: 6 abas principais
DATABASE: 
  • 22+ CNAEs
  • 15 ramos
  • 27 estados
  • 100+ equipamentos
```

---

## ✅ Conclusão

Este diagrama mostra como o sistema é:

🎯 **BEM ORGANIZADO**: Cada arquivo tem seu propósito
🔄 **MODULAR**: Componentes independentes
💾 **PERSISTENTE**: Dados salvos automaticamente
📊 **COMPLETO**: Do input até a análise final
🎨 **PROFISSIONAL**: Arquitetura sólida

**Perfeito para apresentar em um trabalho escolar!** 🚀
