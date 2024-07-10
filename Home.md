# GRUPO 7 - 2024.1
## INTEGRANTES
* JOÃO PEDRO FERNANDES SANTOS 
* HENRIQUE GUENA ESPINHA DIAS
## POR QUE RUST?
### CONTEXTO
Rust é uma linguagem compilada de multi-paradigmas que vem ganhando destaque no mercado recebendo investimentos de grandes empresas como Google e Meta além de receber o apoio de grandes instituições como os Estados Unidos da América e ser open sorce, recebendo diversas contribuições da comunidade. O rust busca implementar uma liguagem segura e confiável, de alto desempenho e produtividade.
### DOMÍNIO DA LINGUAGEM
 A liguagem de programação Rust possui um domínio muito influenciado pelos aspectos funcionais suportando, por exemplo, concorrência e funções de alta ordem. Dessa forma Rust se consolidou na área de programação de sistemas, dessa forma o seu atrativo para os usuários além da programação de sistemas concorrentes inclui a implementação de sistemas confiáveis uma vez que rust não possui garbage collector e tem grande ênfase na segurança de memória.
### VERSIONAMENTO
Uma das caracteristícas fundamentais de rust é o fato de a linguagem ser open-source, dessa forma a linguagem passa por diversas versões por ano sendo a atual e estável a versão 1.79.0, porém já existem releases de outras versões ainda não estáveis e que estão disponiveis para contribuição no gitHub.
### AVALIAÇÃO DA LINGUAGEM
Ao avaliarmos a linguagem Rust diante de alguns critérios é possível compreender seu crescimento nos últimos anos:
1. LEGIBILIDADE:
***

Rust possui uma boa simplicidade universal com operadores de acordo com convenções idiomáticas com ampla influência de C e uma alta ortogonalidade tendo diversos conjuntos de regras que podem ser aplicados em diferentes contextos e permite uma alta abstração, não carrega tanta estruturas de controle e seus dados são de fácil Declaração utilizando let, além disso suporta diversas estruturas. Como já citado sua estrutura idiomática é boa além disso possui diversas palavras chave que ampliam sua legibilidade.
Por exemplo:

2. CAPACIDADE DE ESCRITA:
***

O rust possui uma boa simplicidade sendo capaz de combinar diversas estruturas básicas, porém possui uma significativa ortogonalidade o que pode gerar alta complexidade. Porém isso pode ser compensado com sua alta abstração de dados permitindo suporte para diferentes classes e de subprogramas permitindo alta modularidade.


3. CONFIABILIDADE
***

Esse é o ponto chave da liguagem de programação Rust, o rico sistema de tipos de Rust e seu modelo de ownership garantem segurança de memória e segurança de concorrência — e permite que você elimine muitas categorias de erros durante a compilação.

4. CUSTO
***

Rust é extremamente rápido e gerencia memória eficientemente: sem runtime ou garbage collector, podendo potencializar a performance de serviços críticos, rodar em sistemas embarcados, e facilmente integrar-se a outras linguagens.

5. PRODUTIVIDADE
***

Rust possui uma ótima documentação, um compilador amigável com mensagens de erros úteis, e ferramental de primeira qualidade — uma ferramenta integrada de compilação e gerenciamento de pacotes, suporte inteligente para múltiplos editores com autocompleção e inspeções de tipos, um formatador automático, e muito mais.
## PROJETO EM RUST
### PREMISSA
Na ideia do projeto buscamos implementar uma aplicação web que pudesse aplicar e trabalhar com os recursos de segurança do Rust. Portanto, projetamos uma aplicação que trabalha com criptografia de senhas e armazena documentos txt em um banco de dados utilizando os recursos do rust, o framework rockets e uma API, o Twilio, para verificação de dois fatores.
repositorio do projeto:https://github.com/JoaoS4ntos/Tabalho_LP
### CRIPTOGRAFIA
Para criptografar as senhas para o banco de dados utilizamos o algoritmo argon2, que a partir da String da senha forma um hash de 32 bits, como a maioria desses algoritmos é público e comum serem quebrados por brute-force, para aumentar a segurança aplicamos um salt aleatório ao hash da senha, que consiste em adicionar uma String a frente do hash incrementando a dificuldade de invasões e hackings.
### AUTENTICAÇÃO DE DOIS FATORES
Para incrementar a segurança da aplicação e dos arquivos implementamos uma autenticação de dois fatores a partir da API do twilio, que envia a partir dos servidores deles uma mensagem por SMS com um código de 6 dígitos, ao ser inserido o código ele é verificado no banco de dados do twilio e permite ou não o login do usuário.
# REFERÊNCIAS 
https://pt.w3d.community/fatimalima/uma-comparacao-entre-solidity-rust-vyper-e-move-2798
https://doc.rust-lang.org/book/
https://pt.m.wikipedia.org/wiki/Rust_(linguagem_de_programa%C3%A7%C3%A3o)#:~:text=Rust%20%C3%A9%20uma%20linguagem%20de,Possui%20suporte%20nativo%20ao%20WebAssembly.
https://mittechreview.com.br/como-rust-foi-de-projeto-paralelo-a-linguagem-de-programacao-mais-amada-do-mundo/
https://api.rocket.rs/v0.5/rocket/
https://www.twilio.com/docs