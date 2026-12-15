# Seleto

Seleto é uma plataforma de recrutamento para empresas de segurança privada. A empresa divulga uma página de inscrição própria, recebe candidatos a vigilante e acompanha tudo em um painel: quem está na fila, quais documentos estão vencendo, onde ficam os postos de trabalho e se cada posto tem gente suficiente.

O sistema está no ar e foi desenvolvido a partir de julho de 2026.

Este repositório é uma vitrine. O código do Seleto fica em um repositório privado, que pertence ao [enricocbarbosa](https://github.com/enricocbarbosa), com quem construí o sistema. Aqui estão a descrição do produto, as telas, as decisões técnicas e a lista das partes em que eu trabalhei. Todas as imagens usam dados inventados, e a empresa que aparece nelas, "Alfa Segurança", não existe.

![Visão geral do painel](docs/imagens/visao-geral.png)

## O Seleto em 28 segundos

<a href="docs/videos/seleto-em-28-segundos.mp4"><img src="docs/videos/miniaturas/01.jpg" alt="Miniatura do vídeo curto do Seleto: o mapa de postos com os estados coberto, a renovar e desfalcado e o alerta de reposição" width="640"></a>

Um vídeo curto em motion, com recortes de quatro telas: a busca por proximidade, o score, o mapa de postos e o aviso de vencimento. Ele mostra só uma parte do sistema. As telas usam dados inventados e o fundo do mapa é neutro.

## O Seleto em uso

Cinco gravações de tela, cada uma com uma tarefa de quem usa o sistema: o cursor se move, as teclas são digitadas e a tela responde. Nenhuma percorre o painel inteiro.

<a href="docs/videos/uso-inscricao-do-candidato.mp4"><img src="docs/videos/miniaturas/02.jpg" alt="Miniatura da gravação da inscrição do candidato" width="420"></a>
<a href="docs/videos/uso-busca-por-proximidade-e-score.mp4"><img src="docs/videos/miniaturas/03.jpg" alt="Miniatura da gravação da busca por proximidade e do score" width="420"></a>
<a href="docs/videos/uso-mapa-de-postos.mp4"><img src="docs/videos/miniaturas/04.jpg" alt="Miniatura da gravação do mapa de postos" width="420"></a>
<a href="docs/videos/uso-resumo-e-filtro-de-cnv.mp4"><img src="docs/videos/miniaturas/05.jpg" alt="Miniatura da gravação do resumo e do filtro de CNV" width="420"></a>
<a href="docs/videos/uso-personalizacao-da-pagina.mp4"><img src="docs/videos/miniaturas/06.jpg" alt="Miniatura da gravação da personalização da página" width="420"></a>

- [Inscrição do candidato](docs/videos/uso-inscricao-do-candidato.mp4), 23 segundos: a pessoa abre a página da empresa, lê os detalhes de uma vaga, preenche nome, CPF, e-mail e CEP, vê o endereço aparecer sozinho e informa a CNV com a data de vencimento.
- [Busca por proximidade e score](docs/videos/uso-busca-por-proximidade-e-score.mp4), 15 segundos: o recrutador digita um CEP, a lista passa a mostrar a distância até o posto e ele abre a conta do score de um candidato.
- [Mapa de postos](docs/videos/uso-mapa-de-postos.mp4), 12 segundos: o recrutador filtra os postos a renovar, abre um deles, vê quem trabalha ali e pede os candidatos para repor. A lista abre já filtrada e ordenada pela distância até o posto.
- [Resumo e filtro de CNV](docs/videos/uso-resumo-e-filtro-de-cnv.mp4), 23 segundos: a Visão geral com inscrições por mês, funil e situação dos documentos, e depois o filtro que mostra só as CNVs válidas que vencem entre 6 e 12 meses.
- [Personalização da página](docs/videos/uso-personalizacao-da-pagina.mp4), 14 segundos: o recrutador troca a cor da marca e a prévia da página do candidato muda na hora.

A instalação de teste não alcança os serviços externos de CEP e de mapa, então nas gravações a consulta de CEP responde com valores fixos e o fundo do mapa é neutro.

## O problema

Um vigilante só pode assumir um posto com os documentos em dia. Os dois principais são a CNV (Carteira Nacional de Vigilante) e a reciclagem, um curso de atualização que o vigilante repete de tempos em tempos e que também tem prazo de validade. Há ainda o aperfeiçoamento em segurança de eventos, para quem trabalha nesse tipo de posto.

Uma empresa que recebe currículos soltos descobre tarde que a CNV de alguém venceu. Também não sabe, sem muito esforço, quem mora perto de um posto que ficou sem cobertura. O Seleto junta essas informações: cada candidato informa os documentos e as datas de validade na inscrição, e o painel usa esses dados para avisar, ordenar e mostrar no mapa.

## Como funciona

Há dois lados. O candidato abre a página da empresa, preenche o formulário e escolhe as vagas que o interessam. A empresa entra no painel e trabalha a fila.

O formulário pede nome, CPF (validado pelos dígitos verificadores), e-mail, CEP, os dados da CNV e da reciclagem e o currículo, que pode ser um PDF ou DOCX de até 5 MB ou uma experiência digitada. Há um consentimento explícito para o uso dos dados.

O candidato não cria senha. Depois da inscrição ele recebe um magic link, um link pessoal e permanente que serve para editar os próprios dados ou sair da fila a qualquer momento.

![Formulário de inscrição do candidato](docs/imagens/formulario-do-candidato.png)

Cada vaga tem uma página de anúncio com escala, salário, benefícios, requisitos e os locais de trabalho. Uma vaga pode ter de 1 a 5 postos, e cada posto tem o próprio endereço.

<img src="docs/imagens/anuncio-da-vaga.png" alt="Anúncio de uma vaga com locais de trabalho" width="420">
<img src="docs/imagens/vaga-com-postos.png" alt="Edição de uma vaga com seus postos de trabalho" width="420">

## O painel da empresa

A Visão geral, na imagem do topo, mostra o panorama da base: quantos candidatos há, inscrições por mês, o funil entre fila, convidados e contratados, a situação dos documentos, as cidades com mais gente, as vagas mais procuradas e o tempo de espera na fila. Cada gráfico pode ser baixado.

A aba Candidatos traz a lista paginada, filtros que se combinam (vaga, status, CNV, reciclagem, segurança de eventos), favoritos e exportação em CSV. Pelo menu de ações o recrutador convida, contrata, altera o prazo de um contrato, desclassifica ou registra uma ressalva, que é uma anotação interna sobre um problema anterior, como faltar a uma entrevista.

![Lista de candidatos](docs/imagens/candidatos.png)

### Busca por proximidade e score

O recrutador pode digitar um endereço ou um CEP, ou escolher um posto já cadastrado, e a lista passa a ser ordenada pela distância até ali.

![Candidatos ordenados pela distância até um posto](docs/imagens/busca-por-proximidade.png)

Cada candidato recebe um score de aderência de 0 a 100, e o painel mostra a conta ao clicar nele. Proximidade vale até 40 pontos, CNV 20, reciclagem 15, experiência 15 e a relação anterior com a empresa 10. Cada ressalva tira 15 pontos. Sem um endereço de referência, os 40 pontos de proximidade são redistribuídos entre os demais itens, e o painel avisa isso.

![Detalhamento do score de um candidato](docs/imagens/score-de-aderencia.png)

Um controle deslizante filtra pelos meses que faltam para a CNV vencer.

![Filtro por meses restantes até o vencimento da CNV](docs/imagens/filtro-de-vencimento.png)

## Avisos de vencimento de documentos

Todo dia às 9h, horário de Brasília, o servidor confere as datas de validade dos documentos. Quem está perto do vencimento recebe avisos antecipados, 60, 30 e 15 dias antes. Quem já venceu recebe um aviso de documento vencido, e há ainda um lembrete mensal, na primeira terça-feira do mês. Os e-mails levam dois botões: atualizar os dados, que abre o link pessoal do candidato, e sair da fila.

<img src="docs/imagens/email-documento-a-vencer.png" alt="E-mail avisando que um documento vence em 30 dias" width="420">
<img src="docs/imagens/email-documento-vencido.png" alt="E-mail avisando que documentos venceram" width="420">

O painel também mostra um sinal de alerta ao lado do nome de quem tem documento vencendo, e o texto desses e-mails pode ser editado pela empresa. As variáveis entre chaves, como o nome do candidato e o nome da empresa, são trocadas pelo sistema na hora do envio.

![Edição do texto de um e-mail, com prévia](docs/imagens/emails-editaveis.png)

## Mapa de postos

A aba Mapa mostra os postos das vagas sobre o mapa. Um posto é um local físico onde a empresa mantém vigilantes, como a portaria de um condomínio. A empresa pode definir quantas pessoas cada posto precisa ter, e o pino ganha uma cor conforme a situação:

- ficam descobertos: ninguém sobra depois que os contratos em andamento terminarem;
- vazios: o posto não tem ninguém;
- desfalcados: há gente, mas menos do que a meta do posto;
- a renovar: há um contrato vencendo ou um documento a renovar, mas o posto não fica sem ninguém;
- cobertos: nada a fazer por enquanto.

Cada faixa de estado vira um filtro, e a lista ao lado agrupa os postos por estado. Na visão de todas as cidades, o mapa agrupa os pinos próximos em um número, e a lista passa a ser organizada por cidade.

![Mapa de postos de uma cidade](docs/imagens/mapa-de-postos.png)

![Mapa com postos de várias cidades](docs/imagens/mapa-todas-as-cidades.png)

Ao abrir um posto, o painel mostra o endereço, quem trabalha ali e até quando vai o contrato de cada um, e leva direto para os candidatos que podem repor quem está saindo.

![Detalhe de um posto](docs/imagens/mapa-detalhe-do-posto.png)

O botão "Corrigir posições" deixa o recrutador arrastar um pino até o lugar certo. Essa correção fica marcada como manual, para que uma nova geocodificação (a conversão de um endereço em latitude e longitude) não desfaça o ajuste.

O banner vermelho no topo das imagens do mapa é o alerta de reposição. Ele aparece quando um contrato está perto de terminar e pode deixar uma vaga descoberta, com janelas de 30, 15 e 5 dias, e leva para os candidatos que poderiam entrar no lugar.

Nas imagens do mapa deste repositório, o fundo é neutro. O ambiente em que gravei não tem acesso ao provedor de imagens de mapa, então troquei as imagens por uma grade lisa. Pinos, listas, cores e contagens vêm do sistema funcionando. Em uso real o fundo é imagem de satélite, com um mapa de ruas como alternativa.

## Equipe, atividade e personalização

A empresa convida recrutadores para o painel. O feed de Atividade registra quem fez o quê (favoritou, baixou um currículo, desclassificou, editou uma vaga), com recortes diferentes para cada papel.

![Feed de atividade da equipe](docs/imagens/atividade.png)

Na aba Personalizar, a empresa troca logo, banner, cores, estilo e links de redes sociais da própria página de inscrição, com uma prévia que se atualiza enquanto ela preenche.

<img src="docs/imagens/personalizacao.png" alt="Tela de personalização da página do candidato" width="480">

## Como foi construído

O servidor usa Node.js 24 com Express 5. Express é uma biblioteca que recebe os pedidos do navegador e devolve as respostas.

O banco é PostgreSQL 18, acessado com SQL escrito à mão pela biblioteca `pg`, sem ORM. Um ORM transforma tabelas em objetos de programação. Aqui a escolha foi escrever as consultas direto, para ver exatamente o que roda no banco. A estrutura do banco evolui por 35 migrações numeradas: cada migração é um arquivo SQL que altera o banco em ordem, para que qualquer ambiente chegue ao mesmo estado.

Os quatro frontends (a página do candidato, o painel, o site institucional e a área interna de administração) são HTML, CSS e JavaScript puros, sem etapa de build. Build é o passo que compila e empacota o código antes de publicar. O mapa usa a biblioteca Leaflet, copiada para dentro do projeto.

O sistema é multi-tenant: a arquitetura dá a cada empresa um espaço isolado dentro do mesmo sistema, separado por um identificador de empresa em cada tabela, e cada empresa tem seu endereço, como `painel.<domínio>/<empresa>`.

Os serviços de apoio:

- Cloudflare R2 guarda currículos, logos e banners. É um armazenamento de arquivos compatível com o S3 da Amazon. Um segundo bucket, separado, recebe os backups diários do banco.
- Brevo envia os e-mails em produção, por uma API em HTTPS. No desenvolvimento local o envio pode usar o Gmail, e há um modo de teste que só imprime o e-mail no log.
- Railway hospeda o servidor.
- ViaCEP preenche o endereço a partir do CEP, e o Nominatim, do projeto OpenStreetMap, faz a geocodificação.
- As imagens de satélite passam por um proxy dentro do próprio servidor. Os tiles, que são os pedaços quadrados em que a imagem do mapa é dividida, são guardados em cache, e a chave do provedor fica só no servidor. O sistema também alerta quando o consumo chega a 70% do limite mensal de 2 milhões de tiles e quando a chave está perto de expirar.

A página de cada frontend sai com uma CSP (Content Security Policy), uma regra enviada pelo servidor que diz ao navegador de quais origens aceitar scripts. Aqui só o próprio domínio é aceito.

## Dados pessoais e LGPD

O Seleto guarda CPF, endereço e currículo de pessoas, e isso orientou várias decisões:

- O CPF nunca é guardado em claro. O banco guarda um hash HMAC-SHA256 e uma versão mascarada. Um hash é uma impressão digital que não dá para reverter, e o HMAC mistura nele um segredo, o pepper, que fica fora do banco. Assim, um vazamento só do banco não permite descobrir CPFs por tentativa.
- O consentimento é pedido na inscrição, e o botão de sair da fila está em todo e-mail e na página do candidato.
- Candidatos parados por mais de 3 anos são apagados por uma rotina diária de retenção.
- Os endpoints públicos respondem do mesmo jeito para um CPF ou e-mail que já existe e para um que não existe (resposta 202), para que ninguém use o formulário para descobrir quem está cadastrado. Esse cuidado se chama anti-enumeração.
- Há rate limit, um teto de pedidos por período, nas rotas públicas, e um intervalo de 10 minutos entre reenvios de e-mail para o mesmo destinatário.

## Rotinas diárias

Dentro do próprio servidor, todo dia às 9h de Brasília rodam quatro rotinas: a verificação de documentos com os avisos descritos acima, a devolução à fila de quem teve o contrato encerrado, o expurgo por retenção e o backup do banco.

## Minha parte no projeto

Construí o Seleto em dupla com o enricocbarbosa. O histórico do repositório tem 146 commits entre 6 de julho e 10 de setembro de 2026, e cerca de metade é meu. As partes em que mais trabalhei:

- as notificações programadas, com a verificação diária de validade e os e-mails de vencimento;
- o mapa de postos para o controle de cobertura, e o alerta de reposição;
- os dashboards interativos da aba Visão geral;
- a busca por CEP e por proximidade para o recrutador;
- ressalvas, desclassificação e alteração de prazo de contrato;
- a edição dos e-mails e a personalização da página do candidato;
- ajustes para uso no celular, revisões de segurança e a atualização do manual de uso.

O desenvolvimento usou o Claude Code e o GitHub, com uma etapa de revisão de código e revisões de segurança ao longo do projeto.

## Sobre as imagens

Todas as telas vêm de uma instalação local do sistema com dados de demonstração: uma empresa fictícia, candidatos gerados por um script, CPFs inventados e e-mails de exemplo. Parte das imagens foi tirada para o manual de uso do projeto com essa mesma base de teste. Nenhuma tela vem do ambiente em produção, e nenhum dado real aparece aqui. O vídeo em motion usa recortes dessas mesmas telas, e as gravações de tela vêm da mesma instalação de teste.

## Créditos

O Seleto foi construído com o dono do repositório original, [enricocbarbosa](https://github.com/enricocbarbosa).
