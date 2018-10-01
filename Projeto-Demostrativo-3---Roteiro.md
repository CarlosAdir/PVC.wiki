# Roteiro Projeto Demonstrativo 3 - Stereo Vision

## Objetivo

Esta atividade tem como objetivo principal a exploração e desenvolvimento de algoritmos para extração de mapas de profundidade a partir de pares estéreo de imagens.

## Procedimentos

### Requisito 1: estimativa de mapa de profundidade a partir de imagens estéreo retificadas

Considere que os 2 (dois) pares de imagens disponíveis no Moodle (aloe?.png e baby?.png) foram capturados por uma câmera estéreo calibrada, onde os índices L e R indicam as imagens da esquerda e direita respectivamente.

Assuma que essas imagens estejam perfeitamente retificadas e alinhadas em paralelo (ou seja, linhas epipolares são horizontais e yL = yR), com uma distância focal definida f = 3740 pixels e baseline = 160 mm, e que o as coordenadas do mundo X, Y são alinhadas com as coordenadas de coluna e linha das imagens.

Realize as seguintes tarefas:

1) Desenvolva um algoritmo que, para cada par de pontos x,y na imagem do lado esquerdo, encontre o ponto respectivo par de pontos x,y na imagem da direita.
Utilize a ideia básica do algoritmo apresentado em sala de aula, onde a função de comparação seja a Sum of Absolute Differences (SAD, também conhecida como [L1 norm](https://en.wikipedia.org/wiki/Lp_space)) onde a dimensão da janela para template W seja definida pelo usuário no momento do início do cálculo.
Observe que não haverá correlação para todos os pontos das imagens, por exemplo, alguns pontos em 3D são visíveis numa imagem mas são ocluidos ou ficam fora do campo de vista da outra. Há também casos em que uma região da imagem é similar a várias outras regiões, como no caso de regiões contendo objetos sem textura ou parede com lisa.
Proponha uma estratégia para que tais casos sejam identificados e que possam ser descartados nos cálculos da profundidade, no próximo passo. Você pode, por exemplo, usar limiares na função de comparação ou verificar, para cada busca, se o valor mínimo é bem menor que outros valores da função ou se há uma variação pequena para várias posições.
2) Para cada ponto da imagem da esquerda que tenha correspondência com a imagem da direita, calcule os valores das coordenadas X, Y e Z do mundo, seguindo [as equações apresentadas em sala de aula (slide 14)](https://aprender.ead.unb.br/mod/resource/view.php?id=282873).
3) Para todos os pontos calculados, crie duas imagens resultantes, cada uma armazenada num arquivo cujo prefixo do nome é igual ao da imagem original:
    * Um mapa de disparidade, em que cada pixel armazena o valor da distância, em pixels, entre a posicão da coordenada atual (do pixel na imagem da esquerda) e esse mesmo ponto na imagem da direita.
    Normalmente, o valor da disparidade será relativamente pequeno e a imagem gerada ficaria muito escura. Para evitar esse problema, multiplique a matriz resultante por um fator tal que o maior valor presente na imagem seja 255. Seu relatório e seu arquivo read_me.txt devem informar como mapear dos valores da imagem de disparidades de volta para unidades de distância em pixels.
    Regiões onde não foi possível calcular a disparidade devem ser indicadas pelo valor 0.
    O nome desse arquivo deve conter o sufixo "\_disp.png".
    * Um mapa de profundidade, em que cada pixel armazena o valor da coordenada Z (ao longo do eixo da imagem), em milimetros, dos pontos observados.
    Note que, como as imagens digitais normalmente armazenam somente valores entre 0 e 255, será necessário normalizar os valores do mapa de profundidade, de forma que o maior valor seja 255. Seu relatório e seu arquivo read_me.txt devem informar como mapear dos valores da imagem de profundidade de volta para unidades em milimetros.
    Regiões onde não foi possível calcular a profundidade devem ser indicadas pelo valor 255.
    O nome desse arquivo deve conter o sufixo "\_depth.png".


### Requisito 2: câmeras estéreo com convergência

Assim como no Requisito 1, o objetivo deste requisito é gerar mapas de profundidade a partir de um par de imagens da mesma cena, porém dessa vez, as câmeras convergem para o objeto, ou seja, seus planos de projeção não são paralelos e yL é diferente de yR.

Use as imagens do Morpheus e os dados de calibracão contidos no arquivos Morpheus*.txt fornecidos no Moodle .
Será necessário optar por:

* Computar a homografia de uma camera para a outra, de forma que as linhas epipolares fiquem alinhadas com o eixo X; ou
* Calcular a matriz fundamental F para se obter as linhas epipolares.

Se ambas as soluções acima forem implementadas, comparem-nas ao realizar os experimentos do próximo requisito e isso te dará direito a um bônus.

Construa o mapa de disparidade e de profundidade das imagens do Morpheus, assim como feito para o requisito 1.

### Requisito 3: paralelepípedo

Usando cliques do mouse, meça as dimensões do que seria a menor caixa possível para colocar dentro dela o sofá do Morpheus, ou seja, informe a largura, altura e profundidade do sofá.

### Requisito 4: análise de parâmetros

Descreva os resultados alcançados no relatório. Se possível, proponha melhorias na implementação realizada. Avalia as características da imagem de profundidade obtida e a relação existente entre o tamanho da janela de busca (W) e a precisão esperada (i.e. observe o contorno dos objetos na cena) deste mapa de profundidade resultante. Discuta as vantagens e desvantagens da estratégia usada para decidir se uma região é ou não encontrada na outra imagem. Qual é o efeito de regiões uniformes (ex. paredes lisas) nos seus resultados? Se você consegue pensar num algoritmo melhor (mas não teve tempo de implementá-lo), por favor discuta-o.

## Instruções para Elaboração do Relatório

O relatório deve demonstrar que a respectiva atividade foi realizada com sucesso e que os princípios subjacentes foram compreendidos.

Deverá conter as seguintes partes:

1) Identificação: Possuir a indicação clara do título do projeto demonstrativo abordado, a data da sua realização, a identificação da disciplina/turma, nome do autor, e quando houver, número de matrícula e email.
2) Resumo: breve resumo do projeto
3) Introdução: Apresentar de forma clara, porém sucinta, os objetivos do projeto demonstrativo. Deve conter a teoria necessária à realização da atividade do projeto demonstrativo proposto. Utilize sempre fontes bibliográficas confiáveis (livros e artigos científicos), evitando utilizar única e exclusivamente fontes de baixa confiabilidade (Wikipedia, Stackoverflow,...).
4) Metodologia: É dedicada à apresentação dos materiais e equipamentos, descrição do arranjo experimental e uma exposição minuciosa do procedimento do projeto demonstrativo realmente adotado. Detalhar os métodos implementados para cada requisito do projeto (use sub-seções).
5) Resultados: Nesta parte são apresentados os resultados das implementações efetuadas, na forma de tabelas e gráficos, sem que se esqueça de identificar em cada caso os parâmetros utilizados. Caso o projeto demonstrativo tenha vários requisitos independentes, você pode criar uma seção para cada requisito e apresentar sub-seções de metodologia e resultados para cada um.
6) Discussão e Conclusões: A discussão visa comparar os resultados obtidos e os previstos pela teoria. Deve se justificar eventuais discrepâncias observadas. As conclusões resumem a atividade de laboratório e destacam os principais resultados e aplicações dos conceitos vistos.
7) Bibliografia: Citar as fontes consultadas, respeitando as regras de apresentação de bibliografia (autor, título, editora, edição, ano, página de início e fim).

O relatório deverá ser confeccionado em editor eletrônico de textos com no máximo 7 (sete) páginas (sem contar as referencias bibliográficas), utilizando obrigatoriamente o padrão de formatação descrito no arquivo de exemplo disponibilizado aqui, para processadores de texto LaTeX. Não serão permitidos relatórios confeccionados em outro processador de texto, ou usando um modelo diferente do padrão LaTeX disponibilizado.

## Instruções para Submissão da atividade de Projeto Demonstrativo

Esta tarefa consiste na submissão de um arquivo único Zipado, contendo um arquivo PDF do relatório elaborado e também o código fonte desenvolvido, obrigatoriamente em C/C++ ou Python, e um arquivo com diretivas de compilação em Linux. 

A estrutura de diretórios deverá ser:

* PrimeiroNome_UltimoNome__PrimeiroNome_UltimoNome
    * /data
        * MorpheusL.jpg
        * MorpheusL.txt
        * MorpheusR.jpg
        * MorpheusR.txt
        * aloeL.png
        * aloeR.png
        * babyL.png
        * babyR.png
    * /relatorio
    * /src
    * PrimeiroNome_UltimoNome__PrimeiroNome_UltimoNome.pdf

No arquivo de submissão <b>não inclua o diretório data<b>.

O código submetido deverá ser obrigatoriamente compilável (para permitir a avaliação pelo professor/tutores) em ambiente Linux. Para referência, o ambiente Linux que será utilizado para a correção das atividades é Ubuntu 16.04 64 bits utilizando a versão 3.2.0 do OpenCV e Python 3.5.2.

O programa será avaliado rodando do diretório raiz a seguinte linha de comando:

Python:

```
python ./src/pd3.py --r1
```

C++:

```
cmake ./src
./src/make
./src/pd3 --r1
```

Arquivos de saída deverão ser salvos no diretório raiz. 

Alunos de graduação podem fazer o projeto em duplas. 