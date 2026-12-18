# Brasileirão Feminino

Painel da Série A1 feminina de 2016 a 2026. Traz os campeões, a classificação de cada temporada, a tabela geral e as artilheiras, e compara a liga com a Série A masculina.

Página: https://1921riuler.github.io/brasileirao-feminino/

- **Método:** [base-futebol-br/analises/feminino](https://github.com/1921riuler/base-futebol-br/tree/main/analises/feminino).
- **Dados:** API-Football. Só medidas derivadas são publicadas.

## Como atualizar

1. Rode `python coleta/coletar_feminino.py <ano>` no fut_data.
2. Rode `python analises/feminino/analise.py ../brasileirao-feminino/dados.json` na base.
3. Faça o commit do `dados.json`.
