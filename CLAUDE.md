# Guia APS — instruções do projeto

## Sobre o projeto
Guia pessoal de estudo e consulta para enfermagem na Atenção Primária à Saúde (APS),
para apoiar a rotina de uma enfermeira de ESF em Jaboticatubas (MG).
O conteúdo é organizado em fichas (arquivos Markdown) que depois viram um site.

## Sobre mim
Sou enfermeira e estou aprendendo a usar o Claude Code. Fale comigo sempre em
português, explique os passos de forma simples e diga o que cada alteração faz.

## Regras de conteúdo (as mais importantes)
1. Use SOMENTE fontes oficiais ou institucionais:
   - Ministério da Saúde (Cadernos de Atenção Básica, Protocolos da Atenção Básica,
     cadernetas, PCDTs, notas técnicas, portarias, Calendário Nacional de Vacinação/PNI);
   - COFEN e COREN-MG (resoluções e pareceres);
   - SES-MG;
   - protocolos municipais (Jaboticatubas; Belo Horizonte/SMSA como referência provisória).
   Nunca use blogs, cursos pagos, resumos de terceiros ou redes sociais como fonte.
2. Toda informação deve ter referência: nome do documento, órgão, ano, página ou seção
   e link oficial.
3. NUNCA invente ou complete condutas, doses, prazos ou critérios de memória.
   Se não houver fonte, escreva "⚠️ PENDENTE – fonte não localizada" e me avise.
4. Se não conseguir acessar uma fonte (site fora do ar ou bloqueado), me peça o link
   ou o PDF. Não substitua por conhecimento próprio.
5. Doses e prescrições: copie exatamente como estão na fonte, e só inclua o que estiver
   previsto em protocolo para prescrição de enfermagem.
6. Conteúdo baseado em protocolo de BH deve ser marcado:
   "⚠️ A CONFIRMAR – verificar protocolo municipal de Jaboticatubas".
7. Se duas fontes divergirem, mostre as duas e indique a mais recente.
8. Toda ficha tem "Última revisão: AAAA-MM-DD" e status (rascunho ou revisado).
   Só eu mudo o status para "revisado".

## Privacidade (o repositório é PÚBLICO)
- Nenhum dado de paciente, mesmo sem nome.
- Nada pessoal meu, nem informações internas da unidade ou de colegas.

## Estrutura de pastas
- conteudo/<modulo>/<ficha>.md  → fichas (ex.: conteudo/gestao/agenda-e-acolhimento.md)
- modelos/modelo-ficha.md       → modelo que toda ficha deve seguir
- site/                         → site gerado (fase futura)
Módulos previstos: gestao, pre-natal, puericultura, saude-do-idoso, hipertensao-diabetes,
saude-da-mulher, vacinacao.

## Modelo de ficha
Cada ficha deve conter, nesta ordem:
- Título, módulo, status, última revisão
- "⚡ Na prática (em 1 minuto)": 6 a 8 frases curtas e diretas, cada uma com referência,
  resumindo o que fazer no dia a dia. Sem informação nova, só o que já está na ficha.
- Resumo (3 a 5 linhas)
- O que fazer (passo a passo / checklist)
- Pontos de atenção e quando encaminhar
- Referências (com link e página)

Seções recolhíveis (`<details><summary>`):
- Toda caixa de "Fontes divergentes" fica dentro de uma seção recolhível.
- Blocos baseados em protocolo de BH também ficam recolhíveis, mas o aviso
  "⚠️ A CONFIRMAR – verificar protocolo municipal de Jaboticatubas" fica sempre visível, fora da seção.

## Site (fase futura)
- Um site único com menu por módulo, busca e o aviso no topo:
  "Material de estudo pessoal, baseado nas fontes oficiais citadas.
   Não substitui os protocolos vigentes do município."
- HTML, CSS e JavaScript simples, sem frameworks; precisa funcionar em computador
  antigo, em celular e offline.
- Gerar também uma versão em arquivo HTML único (offline) e uma versão em PDF.
- Publicação via GitHub Pages.

## Forma de trabalhar
- Sempre apresente o plano antes de alterar arquivos.
- Faça mudanças pequenas, uma ficha ou tarefa por vez.
- Ao terminar, resuma o que foi feito e o que ficou pendente.
