# TCC - Identificação de moedas dos EUA

## Tema
Protótipo de identificação de moedas dos Estados Unidos por visão computacional.

## Escopo inicial
- moedas dos EUA
- período de 1900 a 1950
- 4 classes:
  - penny   -1 cent
  - nickel  -5 cent      
  - dime    -10 cent
  - quarter -25 cent

## Objetivo do protótipo
1. Detectar/recortar a moeda na imagem
2. Classificar a moeda em uma das 4 classes
3. Exibir top-1 e top-3

## Estrutura do projeto
- `data/raw`: imagens originais
- `data/cropped`: imagens recortadas
- `data/split`: treino, validação e teste
- `src`: scripts do projeto
- `models`: modelos treinados
- `results`: métricas e previsões