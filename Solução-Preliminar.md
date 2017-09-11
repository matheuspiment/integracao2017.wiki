# **Documento de Proposta de Solução - _DPS_**

## 1. Introdução

Este documento visa produzir uma proposta de solução ao se definir a necessidade de um Sistema para apresentação do PPC (Projeto Pedagógico de Curso), o qual refere-se a apresentação do PPC do curso de Engenharia de Software do Instituto de Informática da Universidade Federal de Goiás. Faz parte deste documento a descrição de atributos necessários para a compreensão do Sistema, também será descrito o sistema de forma contextual, destacando o seu posicionamento frente ao problema.

### 1.3. Definições, Acrônimos e Abreviações
Abaixo serão apresentados alguns conceitos de documentação de software desejáveis para o melhor entendimento deste documento e termos aplicados ao contexto da universidade:

1. UFG - Universidade Federal de Goiás;
2. INF - Instituto de Informática;
3. PPC - Projeto Pedagógico de Curso;
4. BES - Bacharel em Engenharia de Software;
5. ES - Engenharia de Software;
6. UML (Unified Modeling Language) - Linguagem de modelagem que define representações de um sistema de forma padronizada com o objetivo de facilitar a compreensão;
7. KAs - Áreas de conhecimento;
8. SWEBOK (The Guide to the Software Engineering Body of Knowledge) - Descreve conhecimentos geralmente aceitos sobre engenharia de software. Suas 15 áreas de conhecimento (KAs) resumem os conceitos básicos e incluem uma lista de referência que indica informações mais detalhadas;
9. FRAMEWOKS - Abstração que une códigos comuns entre vários projetos de software provendo uma funcionalidade genérica;
10. SEO (Otimização para mecanismos de busca) - É um conjunto de técnicas de otimização para sites, blogs e páginas na web. Essas otimizações visam alcançar bons rankings orgânicos gerando tráfego e autoridade para um site ou blog.

## 2. Visão Geral
A solução consiste em uma aplicação web que por meio de diversos artifícios, como busca, indexação de conteúdo/disciplinas, e mídias, promova e facilite a compreensão do PPC do BES através da interatividade. O mapeamento entre as disciplinas e as áreas do SWEBOK, uma vez que esclarecer a "intersecção" entre esses dois artefatos é um dos principais objetivos da aplicação, seguido de uma "interface agradável" ao usuário.

## 3. Descrição do Problema e Proposta de Solução

| \ | Estrategia|
|--|---|
| **Problema:** | Documento extenso e formal, escrito por acadêmicos para atender o público acadêmico e, em consequência, “difícil” de ser consumido pela sociedade em geral.|
| **Solução:**  | Produzir uma “presença na web” correspondente ao Projeto Pedagógico desse curso que seja de “fácil consumo” pela sociedade em geral. |

---

| \ | Estrategia|
|--|---|
| **Problema:** | Realizar a divisão do conteúdo de forma logica.|
| **Solução:**  | Dividir o conteúdo de acordo com as áreas de conhecimento do SWEBOK. |

---

| \ | Estrategia|
|--|---|
| **Problema:** | Dificuldade no manuseio/localização no sistema. |
| **Solução:**  | Definir uma barra na horizontal superior fixa com as principais opções de menu de busca, que direciona o usuário a opção desejada. |

---

| \ | Estrategia|
|--|---|
| **Problema:** | Apresentação de disciplinas, ementa e bibliografias. |
| **Solução:**  | Realizar uma apresentação intuitiva e dinâmica. |

---

| \ | Estrategia|
|--|---|
| **Problema:** | Apresentação de fluxo e pré-requisitos. |
| **Solução:**  | Realizar apresentação de fluxo sugerido por semestre de forma a destacar os pré-requisitos, tudo isso de forma interativa. |

---

| \ | Estrategia|
|--|---|
| **Problema:** | Busca rápida de conteúdo. |
| **Solução:**  | Fixar na barra horizontal superior um campo de busca, utilizar recursos de busca inteligente com o desenvolvimento em código semântico, utilizando recursos como [lunrjs](https://lunrjs.com/) e documento json com a estrutura de chave (tópicos) e valor (palavras-chave para o tópico)|

## 4. Ferramentas e Apoio

![imagens](https://github.com/matheuspiment/integracao2017/blob/master/docs/bibliotecas.png)

![imagens](https://github.com/matheuspiment/integracao2017/blob/master/docs/ferramentas.png)

![imagens](https://github.com/matheuspiment/integracao2017/blob/master/docs/linguagens.png)















### Estratégia preliminar de solução do trabalho

Como solicitado a solução consiste em uma aplicação web que por meio de diversos artifícios, como busca, indexação de conteúdo/disciplinas, e mídias, promova e facilite a compreensão do PPC do BES através da interatividade. O mapeamento entre as disciplinas e as áreas do SWEBOK está sendo realizado e é de estrema importância, uma vez que esclarecer a "intersecção" entre esses dois artefatos é um dos principais objetivos da aplicação, seguido de uma "interface agradável" ao usuário.
  
### Infraestrutura: identificação das ferramentas e bibliotecas a serem empregadas no desenvolvimento da solução do trabalho

#### Frameworks:

* Bootstrap
* [Bootstrap Table](http://bootstrap-table.wenzhixin.net.cn/)
* UI Kits

#### Ferramenstas:

* Atom - Text Editor
* GitHub
* Ferramenta de Desenvolvimento do Google Chrome - DevTools
* "Gerenciador" de Projeto, como Trello ou GitHub Projeto

#### Bibliotecas:
* jQuery
* Chartist.js
* PhotoSwipe
* SweetAlert2

#### Recursos:
* [Unsplash](https://unsplash.com/) - para imagens

