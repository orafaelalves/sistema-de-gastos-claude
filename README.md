# O meu sistema de gastos no Claude

Eu parei de anotar gastos. Agora eu falo, mando a foto do cupom ou o PDF do comprovante pelo celular, e o Claude registra tudo num painel.

Aqui estão os dois textos do vídeo, prontos para copiar:

- [`instrucoes_do_projeto.txt`](instrucoes_do_projeto.txt): as instruções do projeto (o que ensina o Claude a registrar).
- [`prompt_do_painel.txt`](prompt_do_painel.txt): o prompt que cria o painel (o artefato que guarda e mostra os gastos).

## Como montar (3 peças)

1. **O projeto.** No computador, abra o Claude, entre em **Projetos** e clique em **+ Novo projeto**. Dê um nome (eu chamei de "Meus Gastos"). Se aparecer a opção de coordenador do projeto, deixe desligada.
2. **O painel.** Abra uma conversa dentro do projeto e cole o conteúdo de `prompt_do_painel.txt`. O Claude cria o artefato "Meu Painel de Gastos". Copie o link dele.
3. **As instruções.** No projeto, clique em **Definir instruções do projeto**, cole o conteúdo de `instrucoes_do_projeto.txt`, troque `[LINK DO SEU PAINEL]` pelo link que você copiou e clique em **Salvar instruções**.

Antes de usar, ajuste nas instruções as **suas** contas, cartões (com o dia que fecha e o dia que vence) e categorias.

## Configure o seu painel (por mensagem)

O painel começa vazio. No próprio projeto, mande:

- **orçamento:** "meu orçamento de mercado é 1.200 e de lazer é 300";
- **renda:** "minha renda é 6.200";
- **contas fixas:** "aluguel de 1.650, todo dia 5, Pix no Nubank" (uma por mensagem ou várias de uma vez);
- **cartão novo:** "cartão Itaú final 1234, fecha dia 10, vence dia 17, limite 3.000".

Para mudar ou tirar alguma coisa, é só falar: ele mostra o que vai mudar e só altera depois do seu "sim".

## No dia a dia (pelo celular)

Abra o app do Claude, entre no projeto e mande:

- **uma fala:** toque no microfone e diga, por exemplo, "sorvete, dez reais, débito no Nubank";
- **uma foto** do cupom ou da nota fiscal;
- **um PDF** do comprovante de um Pix ou de um boleto.

Ele confere se o gasto já existe antes de gravar e responde numa linha só, para você conferir.

## Para testar

A pasta [`arquivos-de-exemplo`](arquivos-de-exemplo) tem um cupom de mercado e dois comprovantes **fictícios** para você testar o sistema sem usar os seus dados.

## Cuidados

- Projetos existem em todos os planos do Claude (no grátis, até 5). Para o painel **guardar os dados** entre as visitas, é preciso o plano Pro ou acima.
- Confira a resposta de cada lançamento: foto torta ou cortada pode sair errada.
- O painel tem os seus gastos. Use o armazenamento pessoal e não compartilhe o link.
