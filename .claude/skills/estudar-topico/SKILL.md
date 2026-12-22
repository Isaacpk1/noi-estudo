---
name: estudar-topico
description: Estudar um tópico da trilha da NOI neste repositório. Use quando o aluno pedir para estudar, praticar ou começar um tópico, ou perguntar o que estudar agora.
---

# Estudar um tópico da NOI

1. Descubra o tópico. Se o aluno não disse qual, chame `trilha_consultar` e proponha o próximo tópico da trilha.
2. Chame `skill_ler` com o slug do tópico e siga as seções da skill, na ordem: introduzir, praticar no repo e quando passar ao recomendado.
3. Para cada exercício de prática, crie a pasta `topicos/<slug>/<nome-do-exercicio>/` e deixe o aluno escrever o código. Ajude com perguntas e dicas antes de mostrar uma solução.
4. Quando a skill disser que ele está pronto, chame `exercicio_recomendado_pedir` e mande o aluno resolver o recomendado no editor da NOI. Depois, `submissao_resultado` mostra como ele foi.
5. No fim, lembre o aluno de fazer commit e push: é assim que a coordenação vê a prática dele.

Se uma ferramenta disser que o aluno está em simulado ou na prova de entrada, pare e não ajude com exercícios até ele terminar.
