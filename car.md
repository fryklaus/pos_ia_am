# 📄 Estudo de Caso: Dados de Carros**

Imagine que você foi contratado por uma **consultoria automotiva** que recebeu acesso a um dataset contendo informações sobre veículos usados (preço, fabricante, modelo, quilometragem, ano de fabricação etc.).

O objetivo é **entender melhor o mercado** e **apoiar decisões de negócio**, como quais marcas são mais valorizadas, como a idade influencia no preço e se existem padrões interessantes nos dados.

Sua missão é explorar o dataset e responder as perguntas abaixo e criar um modelo preditivo para estimar o preço dos carros.

## 🚗 Parte 1 – Conhecendo os dados

1. Quantos **fabricantes (Manufacturer)** diferentes existem na base?
Existem 5 fabricantes na base apresentada

2. Quantos **modelos (Model)** distintos estão cadastrados?
Há 15 modelos diferentes neste dataset

3. Em que ano surgiu o **primeiro carro híbrido** da base?
Em 1984 o primeiro híbrido aparece na base

4. Qual fabricante tem, em média, os **carros mais caros**?
Porshe tem os carros mais caros

5. Quais são os **5 modelos mais baratos** em média?
Fiesta, Polo, Yaris, Golf e Focus.

6. A distribuição de preços parece **simétrica ou apresenta outliers** (carros muito caros/baratos)? Você acha que devemos remover esses outliers?
Apresenta Outliers, mas eu acho que não tem que ser removidos, representam o mercado de uma certa forma.


## ⛽ Parte 2 – Quilometragem e idade

1. Calcule a **idade** dos carros (considerando o ano atual como 2025).
2. Crie a variável `km_per_year` = quilometragem total ÷ idade.
3. Qual carro apresenta a **maior relação km rodados por ano**?
4. Existe alguma **tendência clara** de que carros mais velhos rodam mais por ano?

## 💰 Parte 3 – Relação ano × preço

1. Faça um gráfico do **preço médio dos carros por ano de fabricação**.
2. Em quais anos houve uma **queda brusca** em relação ao ano anterior?



Deixei a parte 2 e 3 no ipynb