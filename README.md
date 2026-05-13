# Briefing Dr. Issac Penafort · Selectus

Página estática para coleta de briefing do projeto Landing Page do Dr. Issac Penafort, psiquiatra em Manaus.
Single file HTML, sem dependências de build, pronto para deploy no Vercel ou qualquer servidor estático.

## Como funciona

A página renderiza 10 seções de briefing dinamicamente a partir de um array em JavaScript. Cada resposta digitada é salva automaticamente no `localStorage` do navegador do cliente. Ao final, ele clica em **Exportar** e baixa um arquivo `.md` com todas as respostas formatadas, que devolve para a equipe Selectus pelo WhatsApp.

Nenhuma resposta sai do navegador do cliente sem ação dele. Privacidade total.

## Stack

* HTML5 + CSS custom (sem framework)
* Vanilla JavaScript
* Google Fonts (Fraunces + Manrope + JetBrains Mono)
* `localStorage` para persistência local

## Estrutura de seções

```
01. Sobre o Dr. Issac
02. Atendimento e modalidades
03. O paciente ideal
04. Método e diferencial clínico
05. Transformação e resultados
06. Quebra de objeções
07. Investimento e logística
08. Mercado e posicionamento
09. Objetivos da página
10. Materiais e ativos
```

Total: ~50 perguntas estratégicas, briefing enxuto pensado para um médico com agenda apertada.

## Paleta visual

Adaptada do Instagram do Dr. Issac, verde-água sage como cor de marca, off-white quente como fundo, dourado discreto para acentos.

```css
--verde-sage: #4A7A6A
--verde-marca: #5C8C7C
--verde-profundo: #2A4A3F
--branco-quente: #F8FBFA
--dourado: #B89262
```

## Deploy no GitHub + Vercel

### Passo 1, subir para o GitHub

1. Crie um repositório novo em github.com/new
2. Nomeie como `briefing-issac` e marque como Public (ou Private)
3. Faça upload dos arquivos `index.html` e `README.md`
4. Commit

### Passo 2, conectar no Vercel

1. Acesse vercel.com e faça login com sua conta GitHub
2. Clique em *Add New Project*
3. Selecione o repositório `briefing-issac`
4. Framework Preset: *Other*
5. Clique em *Deploy*

Em ~30 segundos sua URL fica pronta no formato:
`https://briefing-issac.vercel.app`

### Passo 3 (opcional), domínio personalizado

Se quiser uma URL mais profissional, tipo `briefing.selectus.com.br/issac`:

1. No painel do projeto Vercel, vá em *Settings → Domains*
2. Adicione o domínio desejado
3. Configure o DNS conforme instruções do Vercel

## Como personalizar

### Trocar texto da capa, intro ou rodapé

Edite direto no HTML, nas seções:

* `<section class="hero">` para a capa
* `<div class="intro-block">` para o bloco de introdução
* `<footer class="site-footer">` para o rodapé

### Trocar perguntas

As perguntas estão no objeto `SECTIONS` no `<script>` no final do arquivo.

Cada seção tem o formato:

```js
{
  id: 'identificador-unico',
  title: 'Título da Seção',
  kicker: 'Subtítulo curto',
  intro: 'Descrição da seção',
  questions: [
    {
      id: '1.1',
      label: 'A pergunta em si',
      why: 'Por que essa pergunta importa'
    }
  ]
}
```

### Trocar paleta

Tudo está em CSS variables no topo do `<style>`:

```css
:root {
  --verde-sage: #4A7A6A;
  --verde-marca: #5C8C7C;
  --verde-profundo: #2A4A3F;
  --branco-quente: #F8FBFA;
  --dourado: #B89262;
  ...
}
```

Mude os hex e a página inteira atualiza.

## Limpar respostas (debug)

Para resetar o briefing em um navegador, abra o console (F12) e execute:

```js
localStorage.removeItem('briefing_issac_v1');
location.reload();
```

Ou simplesmente clique no botão **Limpar** no topo da página.

## Checklist de qualidade antes de enviar para o cliente

* [ ] Testar o preenchimento em mobile e desktop
* [ ] Testar a exportação .md, conferir se sai formatado certo
* [ ] Limpar localStorage antes do envio final
* [ ] Configurar domínio personalizado no Vercel (opcional, mas recomendado)
* [ ] Mandar o link para si mesmo no WhatsApp e abrir, confirmar visual no celular

---

Selectus · Parceiro de Crescimento Operacional
