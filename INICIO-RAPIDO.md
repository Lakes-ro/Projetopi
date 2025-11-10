# 🚀 GUIA RÁPIDO - Empreenda Fácil

## ⚡ Início Rápido (3 passos)

### 1. Extrair o ZIP
- Descompacte o arquivo `empreenda-facil.zip`
- Você terá uma pasta chamada `empreenda-facil`

### 2. Abrir no Navegador
- Entre na pasta `empreenda-facil/public`
- **Dê duplo clique** no arquivo `index.html`
- O site abrirá automaticamente no seu navegador

### 3. Começar a Usar
- Preencha os dados na primeira aba
- Navegue pelas abas usando os botões
- Exporte o resultado em PDF ao final

## 🌐 Usar em Rede Local

Se quiser que outros computadores acessem:

### Windows (Método mais fácil)
1. Abra o **Prompt de Comando** (cmd)
2. Digite:
```
cd C:\caminho\para\empreenda-facil\public
python -m http.server 8000
```
3. Descubra seu IP: digite `ipconfig` e veja "Endereço IPv4"
4. Outros computadores acessam: `http://SEU-IP:8000`

### Sem Python instalado?
1. Instale o **Python** (python.org/downloads)
2. OU use **XAMPP/WAMP** e coloque a pasta na pasta `htdocs`
3. OU compartilhe a pasta e abra direto pela rede

## 📱 Navegadores Recomendados
- ✅ **Google Chrome** (recomendado)
- ✅ **Microsoft Edge** (recomendado)
- ✅ Firefox
- ❌ Internet Explorer (NÃO funciona)

## 🎯 Estrutura de Arquivos

```
empreenda-facil/
│
├── public/
│   └── index.html          ← ABRA ESTE ARQUIVO
│
├── src/
│   ├── components/         ← Componentes do sistema
│   ├── pages/              ← Aplicação principal
│   ├── styles/             ← Estilos CSS
│   └── utils/              ← Dados e funções
│
├── README.md               ← Documentação completa
└── package.json            ← Informações do projeto
```

## ✅ Checklist Antes de Apresentar

- [ ] Testei no navegador?
- [ ] Todos os dados preenchem corretamente?
- [ ] Os gráficos aparecem?
- [ ] A exportação funciona?
- [ ] Testei em outro computador da rede?
- [ ] Preparei uma apresentação?

## 🐛 Problemas Comuns

### "As abas não funcionam"
- **Solução**: Abra o console (F12) e veja os erros
- Verifique se TODOS os arquivos foram extraídos

### "Os dados não salvam"
- **Solução**: Verifique se o navegador permite LocalStorage
- Não use modo anônimo/privado

### "Não consigo exportar PDF"
- **Solução**: Permita downloads no navegador
- Verifique se o popup não foi bloqueado

### "Outro computador não acessa"
- **Solução**: Desabilite o firewall temporariamente
- Verifique se estão na mesma rede
- Use o IP correto

## 📞 Dicas para Apresentação

1. **Prepare dados de exemplo antes**
2. **Mostre o fluxo completo: Aba 1 → Aba 6**
3. **Destaque os gráficos na Aba 6**
4. **Mostre a exportação funcionando**
5. **Explique os cálculos (INSS, FGTS, etc)**

## 🎓 Para o Trabalho Escolar

### O que falar:
- ✅ Sistema modular e profissional
- ✅ Cálculos automáticos e precisos
- ✅ Interface intuitiva e moderna
- ✅ Dados reais (CNAEs oficiais)
- ✅ Análise de viabilidade completa

### Destaques técnicos:
- JavaScript modular (ES6+)
- Gerenciamento de estado
- Persistência de dados
- Gráficos interativos
- Design responsivo

## 💡 Customizações Rápidas

### Mudar cores principais:
Abra `src/styles/components.css` e altere:
```css
background: #1e40af; /* Azul principal */
background: #22c55e; /* Verde */
```

### Adicionar mais ramos:
Edite `src/utils/api.js` na seção `equipamentos`

### Alterar custos:
Edite `src/utils/api.js` na seção `custosBase`

## 📊 Dados Incluídos

- **15 ramos de atividade**
- **22+ CNAEs cadastrados**
- **27 estados com custos ajustados**
- **8 tipos de custos de abertura**
- **Cálculos completos de funcionários**

## 🎯 Funcionalidades em Destaque

1. **Busca inteligente de CNAEs**
2. **Ajuste automático por região**
3. **Lista de equipamentos por ramo**
4. **Gráficos de custos**
5. **Análise de viabilidade**
6. **Exportação de relatórios**

## ⚠️ Notas Importantes

- ⚠️ Use navegadores modernos (Chrome/Edge)
- ⚠️ Não funciona offline se usar CDNs
- ⚠️ Os dados são salvos no navegador (LocalStorage)
- ⚠️ Limpar cache apaga os dados salvos

## 📧 Suporte

Problemas? Verifique:
1. **Console do navegador** (F12)
2. **Todos os arquivos estão presentes**
3. **Navegador atualizado**
4. **JavaScript habilitado**

---

## 🎉 Boa sorte no seu trabalho!

Desenvolvido com ❤️ para seu projeto escolar.

**Última atualização**: 2025
**Versão**: 1.0.0
