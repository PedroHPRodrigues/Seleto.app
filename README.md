# Seleto

Conheça o Seleto no nosso site de divulgação: [www.seleto.app](https://www.seleto.app/)

Um vigilante com a CNV (Carteira Nacional de Vigilante) vencida não pode assumir um posto. Se a empresa só percebe isso no dia em que o contrato de alguém termina, sobra um posto vazio e pouco tempo para achar outra pessoa. O Seleto existe para que esse dia não chegue de surpresa.

<a href="docs/videos/seleto-em-28-segundos.mp4"><img src="docs/videos/seleto-em-28-segundos.gif" alt="Vídeo curto do Seleto: a busca por proximidade, o score, o mapa de postos com os estados coberto, a renovar e desfalcado e o alerta de reposição" width="720"></a>

Seleto é uma plataforma de recrutamento para empresas de segurança privada. A empresa abre uma página de inscrição própria, recebe candidatos a vigilante e acompanha tudo em um painel. O sistema está no ar e foi desenvolvido a partir de julho de 2026.

## O problema

Uma empresa de segurança privada vive de postos cobertos. Um posto é o local onde ela mantém vigilantes, como a portaria de um condomínio ou a entrada de um prédio comercial, e cada posto precisa de um número de pessoas. Quando um vigilante sai ou um contrato termina, alguém precisa entrar no lugar, e rápido.

O problema é que o vigilante precisa estar com os documentos em dia para assumir um posto. O principal é a CNV. Há também a reciclagem, um curso de atualização que o vigilante repete a cada dois anos, mais ou menos, e o aperfeiçoamento em segurança de eventos, para quem trabalha nesse tipo de posto. Cada documento tem a sua própria data de validade.

Com os candidatos chegando como currículos soltos, essas datas ficam espalhadas, uma em cada arquivo, e conferir todas com frequência dá muito trabalho. A empresa descobre que a CNV de alguém venceu na hora em que precisa dessa pessoa. E, quando um posto fica sem ninguém, saber quem mora perto vira uma busca manual no meio da pilha de currículos, com o prazo correndo.

## A proposta

O Seleto junta o recrutamento e o controle dos postos no mesmo lugar, e os dois lados se alimentam.

Do lado do candidato, a empresa tem uma página de inscrição própria. Na inscrição a pessoa já informa o CEP, as vagas que lhe interessam e os documentos com as datas de validade. Não precisa criar senha: ela recebe um link pessoal para atualizar os dados ou sair da fila quando quiser.

Do lado da empresa, o painel usa essas informações para trabalhar junto com o recrutador:

- avisa por e-mail o candidato cujo documento está perto de vencer, e mostra um sinal de alerta ao lado do nome dele no painel;
- ordena a fila pela distância até um posto;
- dá a cada candidato uma nota de 0 a 100, o score, que combina a distância, os documentos em dia e a experiência, e mostra a conta na tela quando o recrutador clica nela;
- coloca os postos no mapa e marca cada um pela situação: coberto, a renovar ou desfalcado;
- quando um contrato está perto de terminar e pode deixar o posto descoberto, avisa com antecedência e leva direto aos candidatos que poderiam entrar no lugar.

Com isso o painel responde perguntas que antes davam trabalho: qual documento da fila vence primeiro, quem mora perto do posto que está prestes a ficar sem ninguém e, entre dois candidatos parecidos, por que um aparece na frente do outro.

## Em uso

Duas gravações de tela curtas, de alguém usando o sistema. Cada uma mostra só um pedaço dele, e um clique na animação abre o vídeo em MP4.

### Inscrição do candidato

<a href="docs/videos/uso-inscricao-do-candidato.mp4"><img src="docs/videos/uso-inscricao-do-candidato.gif" alt="Gravação de tela da inscrição de um candidato: formulário preenchido com nome, CPF, e-mail e CEP, e o endereço aparecendo sozinho" width="640"></a>

A pessoa abre a página da empresa, lê os detalhes de uma vaga e preenche os dados. Depois do CEP, o endereço aparece sozinho.

### Mapa de postos

<a href="docs/videos/uso-mapa-de-postos.mp4"><img src="docs/videos/uso-mapa-de-postos.gif" alt="Gravação de tela do mapa de postos: filtro dos postos a renovar, abertura de um posto e pedido dos candidatos para repor" width="640"></a>

O recrutador filtra os postos que precisam de renovação, abre um deles, vê quem trabalha ali e pede os candidatos para repor.

Todas as telas vêm de uma instalação de teste, com uma empresa fictícia (a "Alfa Segurança"), candidatos gerados por script, CPFs inventados e e-mails de exemplo. Nada vem do ambiente em produção. Como essa instalação não alcança os serviços externos de CEP e de mapa, o endereço da gravação da inscrição é um valor fixo e o fundo do mapa é cinza.

## Por baixo

O servidor é escrito em Node.js, que executa JavaScript fora do navegador, e os dados ficam em um banco PostgreSQL. As páginas são feitas em HTML, CSS e JavaScript simples.

Como o Seleto guarda CPF, endereço e currículo de pessoas, a LGPD (Lei Geral de Proteção de Dados) guiou as decisões. O CPF nunca é guardado em claro, o candidato dá o consentimento ao se inscrever e pode sair da fila a qualquer momento.

## Créditos

O Seleto foi feito do zero por mim e pelo [enricocbarbosa](https://github.com/enricocbarbosa), juntos. O código fica em um repositório privado nosso, e por isso este repositório mostra só o produto.
