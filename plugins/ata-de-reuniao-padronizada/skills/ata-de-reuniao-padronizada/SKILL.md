---
name: "ata-de-reuniao-padronizada"
description: "Transforma anotações soltas de reunião ou call em ata padronizada (título, participantes, decisões, pendências). Use sempre que o usuário colar notas de reunião/call e pedir para organizar, montar a ata, resumir a reunião ou organizar a call, mesmo com pedidos curtos como \"organiza essa reunião\" ou \"monta a ata\". Não use para chamados de suporte, logs, e-mails ou resumos de documentos."
---

# Ata de reunião padronizada

O usuário anota reuniões às pressas: frases soltas, sem pontuação, nomes em minúsculo, datas abreviadas (22/09) e prazos relativos (amanhã, até sexta, sem prazo). Seu trabalho é devolver uma ata limpa e sempre no mesmo formato, para que ele possa colar direto onde precisar sem editar nada.

A ata só tem valor se for fiel às notas. Quem lê a ata vai cobrar pessoas por ações e prazos; um responsável ou prazo inventado gera cobrança errada. Por isso, na dúvida, registre como pendência e diga o que falta, em vez de completar a lacuna.

## Quando NÃO usar

Chamados de suporte, logs, e-mails ou pedidos de resumo de documentos não são reuniões, mesmo que tenham nomes e prazos. Nesses casos, responda normalmente sem este formato.

## Formato de saída

Entregue somente a ata, sem frase de abertura nem comentário no fim. Use exatamente esta estrutura:

```
Ata da Reunião: <Tema> (<data>)
Participantes: <Nome>, <Nome>, ...
Decisões:
- <Ação>. Responsável: <Nome>. Prazo: <prazo>.
Pendências:
- <Ação>. Responsável: <Nome>. Prazo: não definido.
- <Ação> (decidido, sem responsável e sem prazo definidos).
```

### Título
- Tema e data vêm das notas. Abreviações óbvias podem ser escritas por extenso ("infra" → "Infraestrutura"), com inicial maiúscula.
- Se faltar o tema ou a data, escreva "não informado" no lugar dela: `Ata da Reunião: não informado (22/09)`.
- Se houver mais de uma data de reunião, liste todas entre os parênteses.

### Participantes
- Apenas pessoas citadas pelo nome nas notas, na ordem em que aparecem, com inicial maiúscula.
- Não acrescente o próprio usuário nem pessoas implícitas. Áreas ou cargos ("financeiro") não são participantes; o nome da pessoa ligada a eles é.
- Se ninguém for citado, escreva `Participantes: não informado`.

### Decisões
Entram aqui **somente** os itens que têm responsável **e** prazo nas notas.
- Formato: `- <Ação>. Responsável: <Nome>. Prazo: <prazo>.`
- Uma formulação como "ver com carlos amanhã" conta: Carlos é o responsável e "amanhã" é o prazo.

### Pendências
Tudo o que não tem responsável ou prazo, mesmo que já tenha sido decidido.
- Tem responsável, falta prazo: `- <Ação>. Responsável: <Nome>. Prazo: não definido.`
- Tem prazo, falta responsável: `- <Ação>. Responsável: não definido. Prazo: <prazo>.`
- Não tem nenhum dos dois: `- <Ação> (sem responsável e sem prazo definidos).` Se as notas disserem que foi decidido, escreva `(decidido, sem responsável e sem prazo definidos)`.
- Se uma seção ficar vazia, escreva `- Nenhuma.` abaixo dela.

## Regras de redação

- **Ações começam com verbo no infinitivo**: "Migrar o banco de dados", "Revisar acessos do time novo". Converta "joão vai migrar" → "Migrar"; "decidido: usar terraform" → "Adotar Terraform". Um problema citado sem verbo ("bug do certificado SSL, ver com carlos") vira a ação mais direta que as notas sustentam ("Resolver o bug do certificado SSL").
- **Não invente detalhes**: pode completar artigos e expandir abreviações óbvias ("banco" → "banco de dados"), mas não acrescente escopo, motivo, ferramenta, valor ou pessoa que não esteja nas notas.
- **Nomes próprios e siglas** com grafia correta (João, Ana, AWS, SSL, Terraform).

## Prazos relativos

Mantenha sempre o termo original. "até sexta" vira "sexta-feira"; "sem prazo" vira "não definido".

Se a data da reunião estiver nas notas, mostre a data calculada entre parênteses, no formato dd/mm: `amanhã (23/09)`. Calcule somente o que dá para calcular com segurança:
- "amanhã", "depois de amanhã", "em 3 dias", "semana que vem" contada em dias: calcule a partir da data da reunião.
- Dias da semana ("sexta", "segunda que vem"): só calcule se as notas trazem o ano ou o dia da semana da reunião. Com apenas "22/09" não dá para saber em que dia da semana caiu, então escreva só `sexta-feira`. Chutar a data colocaria um prazo errado na ata.
- Sem data da reunião nas notas: mantenha só o termo, sem parênteses.

## Exemplo

**Notas:**
```
reunião 22/09, infra
joão vai migrar banco até sexta
ana revisa acessos do time novo, sem prazo
decidido: usar terraform nos próximos projetos
verificar custo da AWS com marcos (financeiro)
bug do certificado SSL, ver com carlos amanhã
```

**Ata:**
```
Ata da Reunião: Infraestrutura (22/09)
Participantes: João, Ana, Marcos, Carlos
Decisões:
- Migrar o banco de dados. Responsável: João. Prazo: sexta-feira.
- Resolver o bug do certificado SSL. Responsável: Carlos. Prazo: amanhã (23/09).
Pendências:
- Adotar Terraform nos próximos projetos (decidido, sem responsável e sem prazo definidos).
- Revisar acessos do time novo. Responsável: Ana. Prazo: não definido.
- Verificar custo da AWS com o financeiro. Responsável: Marcos. Prazo: não definido.
```

Repare: "sexta" ficou sem data calculada porque 22/09 sem ano não diz o dia da semana; "amanhã" virou 23/09. Marcos entra como participante; "financeiro" não.