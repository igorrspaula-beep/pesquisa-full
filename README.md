# Pesquisa Full

Skill do Claude para investigar um tema a fundo, em camadas: visão dominante, ciência, comunidades, garimpo e fontes locais (começando pelo seu país), com hipóteses testadas, nota de evidência de A a D e uma página interativa com o relatório.

## Jeito rápido: copiar e colar um prompt

Copie o texto abaixo e cole numa conversa nova com o Claude:

```
Quero instalar a skill pesquisa-full. Abra e leia inteiro o arquivo
https://raw.githubusercontent.com/igorrspaula-beep/pesquisa-full/main/pesquisa-full/SKILL.md
Se você conseguir salvar skills aqui, me ofereça salvar como a skill
pesquisa-full, sem mudar nada no conteúdo. Se não conseguir, me entregue
um arquivo pesquisa-full.zip com a pasta pesquisa-full e esse SKILL.md
dentro, para eu enviar nas configurações de Skills. No fim, me diga como
usar e faça as perguntas de primeira vez.
```

O Claude não instala uma skill sozinho: ou ele te oferece salvar (quando o app mostra essa opção), ou te entrega o zip para você enviar. Se o prompt não funcionar no seu Claude, use o passo a passo abaixo.

## Como instalar pelo zip

1. Abra o arquivo `pesquisa-full/SKILL.md` deste repositório e baixe (botão "Download raw file").
2. No seu computador, crie uma pasta chamada `pesquisa-full`, coloque o `SKILL.md` dentro dela e compacte a pasta, gerando `pesquisa-full.zip`.
3. No Claude, abra as configurações e vá até a área de **Skills** (em geral fica em Configurações > Capacidades). Ative as Skills, se ainda não estiverem ativas.
4. Use a opção de enviar uma skill e escolha o `pesquisa-full.zip`.

## Como usar

Peça algo como "pesquisa full: [sua pergunta]" ou "investiga a fundo [tema]". O Claude pergunta numa rodada só o tipo de pesquisa (Simples, Mediana ou Completa), para que você vai usar, o seu país e o período, e depois entrega o relatório.

Na primeira pesquisa, você escolhe as suas pré-definições: seu país, o tipo de pesquisa, o uso, o período e o formato do relatório (página interativa, doc, PDF ou Word). Se a memória do Claude estiver ativada, peça para ele lembrar essas escolhas e as próximas pesquisas já saem com elas. Dá para mudar qualquer uma num pedido específico. A skill em si não salva nada: quem guarda é a memória do Claude.
