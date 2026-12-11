## Rotas públicas e rotas protegidas

As rotas protegidas chamam a função **autenticarToken** do arquivo **jwtConfig.ts**, necessitando de token para serem usadas:

```ts
router.post(
  "/estatisticas/reset",
  autenticarToken,
  estatisticaController.reiniciarVerificacoes.bind(estatisticaController),
);
```

Já as rotas públicas não precisam de token:

```ts
router.get(
  "/estatisticas/detalhadas",
  estatisticaController.obterEstatisticasDetalhadas.bind(estatisticaController),
);
```

As rotas protegidas exigem token para endpoints sensíveis do sistema que precisam de proteção. Como **/admin/cadastrar**.
