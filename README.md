# PIX Portal

Angular 21.2.25, Angular CLI/build 21.2.29 e Node.js 24.22.2 LTS (linha suportada oficialmente pelo Angular 21) (fixado em `.nvmrc` e `.node-version`).

```bash
nvm use
npm ci
npm start
npm run build
CHROME_BIN=/usr/bin/google-chrome npm test -- --watch=false --browsers=ChromeHeadless
```

O build usa `@angular/build` (esbuild), e os testes Jasmine/Karma usam Chrome Headless. A saída de produção fica em `dist/sakai-ng/browser`.

Angular e PrimeNG permanecem na linha 21 para preservar a licença MIT da versão Community instalada. O PrimeNG 22 mudou para Community/Commercial; sua adoção depende de confirmar a elegibilidade/licença da empresa antes de atualizar a interface. Consulte o [guia oficial da versão 22](https://primeng.dev/migration/v22). As versões exatas estão no `package.json` e no lockfile.

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Running unit tests

To execute unit tests with the [Karma](https://karma-runner.github.io) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
