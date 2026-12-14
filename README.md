# Perelman

**Exemplificar na escrita e na pesquisa | Exemplification for Academic Writing and Research**

Protocolo de **Itamar Freitas**, versão **0.3.1 experimental**, elaborado com assistência de IA. A edição foi publicada originalmente como `0.3`.

Parte do [IAEduca](https://iaeduca.online/), tarefa "Representar".

Perelman ajuda a criar, localizar e avaliar exemplos em textos acadêmicos, aulas e investigações. O nome homenageia Chaïm Perelman. A base retórica é o *Tratado da argumentação*, escrito com Lucie Olbrechts-Tyteca. As fórmulas EX01, EX02 e EX03 preservam o crédito à dupla. Cada ficha identifica suas outras âncoras e as adaptações metodológicas.

## Uso direto

Em um ambiente compatível com skills, instale a pasta [perelman](perelman) como uma unidade, com o arquivo [SKILL.md](perelman/SKILL.md) e suas referências. Em uma conversa sem a skill instalada, forneça o [SKILL.md](perelman/SKILL.md) e o [protocolo v0.3.1](perelman/references/protocolo.md), além do trecho ou da fonte que deseja examinar. Esse uso vale para a conversa em que os arquivos forem fornecidos.

> Use Perelman para preencher [EXEMPLO AQUI] no parágrafo abaixo. Integre o exemplo ao argumento e deixe a justificativa da fórmula em uma nota separada.

## Pedido orientado

Indique a finalidade em linguagem comum. As oito funções são esclarecer uma ideia, distinguir casos, aprender uma operação, reconhecer a operação em outro contexto, observar a produção do aprendiz, sustentar uma ocorrência, propor uma regularidade e contestar uma afirmação universal. A devolutiva identifica a fórmula pertinente e explicita o que o caso permite afirmar.

> Use Perelman em Pedido orientado. Quero distinguir dois modos de interpretar a expressão “liberdade do trabalho” em uma ata. Construa um contraste hipotético mantendo a mesma fonte.

## Interface opcional

Abra [interface/index.html](interface/index.html) em um navegador. A página apresenta Pedido direto e Pedido orientado. O menu de funções se recolhe após a escolha. Em uma visualização compatível com o encaminhamento ao ChatGPT, **Ver devolutiva** encaminha o pedido à conversa. Em um navegador comum, o botão prepara o texto para copiar e enviar ao chat. A devolutiva é gerada na conversa.

## Modo Acervo

**Estado:** a integração com uma base SQLite específica ainda não foi implementada.

Indique as fontes autorizadas. A resposta deve explicitar a passagem, a referência e o alcance da evidência. Se a busca recuperar evidência insuficiente, a devolutiva deve informar esse limite. Uma base SQLite pode ser conectada separadamente quando estiver acessível e tiver esquema conhecido. A integração com uma base específica permanece pendente.

## Exemplos e avaliação

[AVALIACAO.md](AVALIACAO.md) registra o que foi exercitado e o que ainda precisa ser validado. Consulte [COMO_USAR.md](COMO_USAR.md) para pedidos prontos e [CHANGELOG.md](CHANGELOG.md) para o histórico de desenvolvimento.

## Autoria e citação

Consulte [CITATION.cff](CITATION.cff) para citar o protocolo. Protocolo e documentação sob [CC BY 4.0](LICENSE.md): compartilhar e adaptar é permitido com atribuição e indicação de alterações. As referências bibliográficas de terceiros aparecem nas fichas das fórmulas.

## Relatar um problema

Informe a versão, o modo de entrada, o pedido, a fórmula aplicada e o resultado esperado. Ao usar fontes, indique a passagem autorizada e o localizador.
