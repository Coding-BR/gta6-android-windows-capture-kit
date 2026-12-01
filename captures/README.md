# Capturas enviadas

Cada pasta corresponde a uma execução resumida, identificada pelo login público do GitHub e por um ID de captura. Isso separa contribuições de milhares de participantes sem publicar nomes civis ou informações da conta do Windows.

## Estrutura

```text
captures/
  README.md
  <primeiras-duas-letras-do-login>/
    <github-login-em-minusculas>/
      index.csv
      <capture-id>/
        system.json
        sessions.csv
        report.md
```

Exemplo:

```text
captures/co/coding-br/20261201-pc01-01/
```

Use somente caracteres `a-z`, `0-9` e hífen no login e no ID da pasta. O ID deve identificar uma execução sem conter nome, e-mail, número de série ou caminho local. Para cada execução, copie os arquivos vazios de [templates/submission](../templates/submission/).

## Arquivos permitidos

- `system.json`: especificação resumida do PC, CPU, GPU, drivers e ferramenta de métricas.
- `sessions.csv`: uma linha por etapa medida, com valores agregados.
- `report.md`: resumo humano do resultado e de erros exibidos.
- `index.csv`: índice daquele contribuidor com uma linha por etapa. O particionamento por dono reduz conflitos de merge entre milhares de participantes.

Preencha CPU (fabricante/modelo), GPU (fabricante/modelo), driver gráfico, versão do Windows e ferramenta de métricas antes de enviar o commit de captura. Use `N/D` se algum dado opcional não existir.

Ao adicionar uma pasta de captura, acrescente uma linha para cada etapa concluída no `index.csv` do próprio login. Copie o cabeçalho de [templates/submission/index.csv](../templates/submission/index.csv). Mantenha os valores e o caminho da pasta consistentes com os arquivos individuais. Cite somente o login GitHub público, nunca um nome civil.

## Não coloque aqui

Não aceite dumps, ETL, logs brutos, vídeo, screenshot, código, disassembly, traces de chamadas internas, conteúdo de memória, executáveis, bibliotecas, shaders ou arquivos do jogo. O objetivo é organizar telemetria de desempenho sanitizada. O login GitHub é o único identificador público usado na árvore de pastas.
