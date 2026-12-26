# Plano de reorganizacao

## O que ja foi feito nesta branch

- Criado `README.md` profissional
- Ampliado `.gitignore` para ADVPL e VS Code
- Movidos (com conteudo preservado, SHA igual ao original):
  - `soma.prw`, `tipo_var.prw`, `tipo_fun2.prw`, `forte.tlpp` -> `estudos/basico/`
  - `zlogi03.prw` -> `estudos/logica/`

## O que falta mover localmente com `git mv`

Os arquivos abaixo estao em Latin-1 (ISO-8859), nao em UTF-8. Mover pela API de texto corromperia os acentos, por isso devem ser movidos localmente com `git mv`, que preserva os bytes:

```
git mv Acervo.prw src/biblioteca/
git mv Autores.prw src/biblioteca/
git mv Editoras.prw src/biblioteca/
git mv Emprestimos.prw src/biblioteca/
git mv Usuarios.prw src/biblioteca/
git mv "Lançamento Padrão Financeiro.PRW" src/financeiro/lancamento-padrao-financeiro.prw
git mv updsz.prw src/utils/updsz.prw
git mv "updsz (12.1.23 ou superior).prw" src/utils/updsz-12-1-23.prw
git mv tipo_fun.prw estudos/basico/
git mv zLogi04.prw estudos/logica/
git mv zlogi05.prw estudos/logica/
git mv zLogi06.prw estudos/logica/
git mv zLogi07.prw estudos/logica/
git mv zLogi08.prw estudos/logica/
```

Depois: `git status`, `git commit` e `git push` na mesma branch.
