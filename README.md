# Seleto

Um vigilante com a CNV (Carteira Nacional de Vigilante) vencida não pode assumir um posto. Se a empresa só percebe isso no dia em que o contrato de alguém termina, sobra um posto vazio e pouco tempo para achar outra pessoa. O Seleto existe para que esse dia não chegue de surpresa.

<a href="docs/videos/seleto-em-28-segundos.mp4"><img src="docs/videos/miniaturas/01.jpg" alt="Miniatura do vídeo curto do Seleto: o mapa de postos com os estados coberto, a renovar e desfalcado e o alerta de reposição" width="640"></a>

Seleto é uma plataforma de recrutamento para empresas de segurança privada. A empresa abre uma página de inscrição própria, recebe candidatos a vigilante e acompanha tudo em um painel. O sistema está no ar e foi desenvolvido a partir de julho de 2026.

## Perguntas que o painel responde

- Qual documento de quem está na fila vence primeiro?
- Quem mora perto de um posto que está prestes a ficar sem ninguém? (Um posto é o local onde a empresa mantém vigilantes, como a portaria de um condomínio.)
- Entre dois candidatos parecidos, por que um aparece na frente do outro?

O sistema tem bem mais do que cabe aqui. Quem quiser ver o resto funcionando pode falar comigo.

## Em uso

Duas gravações de tela curtas, de alguém usando o sistema. Cada uma mostra só um pedaço dele.

<a href="docs/videos/uso-inscricao-do-candidato.mp4"><img src="docs/videos/miniaturas/02.jpg" alt="Miniatura da gravação da inscrição do candidato" width="420"></a>
<a href="docs/videos/uso-mapa-de-postos.mp4"><img src="docs/videos/miniaturas/03.jpg" alt="Miniatura da gravação do mapa de postos" width="420"></a>

- [Inscrição do candidato](docs/videos/uso-inscricao-do-candidato.mp4), 23 segundos: a pessoa abre a página da empresa, lê os detalhes de uma vaga e preenche os dados. Depois do CEP, o endereço aparece sozinho.
- [Mapa de postos](docs/videos/uso-mapa-de-postos.mp4), 12 segundos: o recrutador filtra os postos que precisam de renovação, abre um deles, vê quem trabalha ali e pede os candidatos para repor.

Todas as telas vêm de uma instalação de teste, com uma empresa fictícia (a "Alfa Segurança"), candidatos gerados por script, CPFs inventados e e-mails de exemplo. Nada vem do ambiente em produção. Como essa instalação não alcança os serviços externos de CEP e de mapa, o endereço da gravação da inscrição é um valor fixo e o fundo do mapa é cinza.

## Por baixo

O servidor é escrito em Node.js, que executa JavaScript fora do navegador, e os dados ficam em um banco PostgreSQL. As páginas são feitas em HTML, CSS e JavaScript simples.

Como o Seleto guarda CPF, endereço e currículo de pessoas, a LGPD (Lei Geral de Proteção de Dados) guiou as decisões. O CPF nunca é guardado em claro, o candidato dá o consentimento ao se inscrever e pode sair da fila a qualquer momento.

## Créditos

O Seleto foi feito do zero por mim e pelo [enricocbarbosa](https://github.com/enricocbarbosa), juntos. O código fica em um repositório privado nosso, e por isso este repositório mostra só o produto.
