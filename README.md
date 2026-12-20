# Treino em Casa — Halteres e Elástico

PWA de musculação em casa para treinar só com pequenos halteres e elástico, sem banco
(chão, parede e cadeira). Em português do Brasil, instalável no celular e funciona offline.

## O que tem

- **Planos por objetivo**: Hipertrofia (4 dias), Força (3 dias corpo todo) e
  Emagrecimento/Condicionamento (3 circuitos), divididos por dia/grupo muscular.
- **Exercícios** com séries, repetições, descanso, como fazer sem banco e alternativa
  com elástico ou halter.
- **Cronômetro** de treino e temporizador de descanso (30s–2min, com som/vibração).
- **Registro por série**: repetições e peso, com a última vez mostrada para progredir.
- **Objetivos** com data alvo e marcação de concluído.
- **Evolução**: gráfico do maior peso por exercício, volume total e histórico.
- **Medidas corporais** (peso, peito, braço, cintura, quadril, coxa) com gráfico no tempo.
- Dados salvos no aparelho (localStorage), com exportar/importar em JSON.

## Base dos treinos

Séries levadas a 1–3 repetições da falha e sobrecarga progressiva (mais repetições,
elástico mais forte, mais peso, variante unilateral ou descida lenta) — cargas leves
perto da falha geram hipertrofia semelhante a cargas pesadas, e resistência elástica
dá ganhos de força semelhantes aos pesos convencionais quando o esforço é equiparado.
Padrões básicos: agachar, dobrar o quadril (stiff/terra), empurrar, puxar, afundo e
carregar. Referências consultadas: Trainera (hipertrofia em casa), Treino Mestre
(exercícios em casa com halteres), revisões sobre elásticos (Lopes et al.) e cargas
leves (Schoenfeld et al.).

Não substitui orientação médica ou de profissional de educação física.

## Publicar (GitHub Pages)

Settings → Pages → Source: *Deploy from a branch* → Branch: `main` / `(root)` → Save.
O app fica em `https://vcursos.github.io/treino-casa/`.

## Fotos de execução

As fotos de início/fim de cada exercício (pasta `img/`) vêm da base livre
[free-exercise-db](https://github.com/yuhonas/free-exercise-db), publicada sob
**The Unlicense** (domínio público): cópia, modificação e distribuição livres,
para qualquer fim. As imagens foram redimensionadas para no máximo 640 px de
largura. Onde não havia o exercício exato (ex.: versão com elástico), usa-se a
foto do movimento equivalente, sinalizada no app.
