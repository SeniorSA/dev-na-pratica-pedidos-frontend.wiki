Gerando projeto G7
---
Com o backend utilizando EDL podemos utilizar o arquivo `ed.json` que é gerado quando colocamos no arquivo sdl.properties a propriedade `generator.edl = true`.

Ele se encontra no projeto server no diretório `src-gen/main/resources/varejo_pedidos.ed.json`.

Para gerar então o projeto devemos seguir os seguintes passos:

1. Criar uma pasta vazia em um diretório novo para não misturar os projetos já existentes. Nome que vamos usar é `dev-na-pratica-pedidos-frontend`;
2. Copiar o `varejo_pedidos.ed.json` para a pasta `dev-na-pratica-pedidos-frontend`;
3. Gerar o projeto com o comando `frontend-generator all`;
4. Executar o comando `npm i`;
5. Alterar dentro do arquivo  `src/environments/environment.ts` o parâmetros `ignorePermissions` para `true`;
6. Garantir que o backend esteja funcionando;
7. Acessar o admin do homologx para poder ter o cookie de autenticação;
8. Subir o projeto com o comando `npm start`;


Desafios
---

### Desafio 1
Criar 2 componentes onde o segundo depende das informações do primeiro, conforme informações abaixo:

* Criando os componentes
```
 ng g c features/main/components/panel-form --spec=false
 ng g c features/main/components/panel-info --spec=false
```

* Adicionar os `dois componentes` no `main.componet.html` para serem exibidos, um em cada `<p-panel></p-panel>`

* Criar um serviço para comunicação entre componentes

```
ng g s features/main/main --spec=false
```

* Dentro do serviço criado acima remover o `constructor` e adicionar as seguintes variáveis e os métodos:

```
private client$ = new Subject<any>();

public setClient(data: any) {
  this.client$.next(data);
}

public getClient(): Observable<any> {
  return this.client$.asObservable();
}
```

* Injetar o serviço nos `Dois` componentes para um setar e o outro poder ouvir e mostrar no html. Dica: Não esqueçam de adicionar em provider o serviço;

* Dentro do componente panel-form criar um `formBuilder.group` criando 2 campos `id` e `nome`;

* Novamente no componente panel-form criar um método publico `onChangeClient` para receber o evento de alteração do input;

* Dentro do método `onChangeClient` chamar `setClient` do serviço injetado que criamos passando os valores do `this.formBuilder`;

* No html do panel-form criar um formulário com os campos de id e nome vinculando ao formBuilder criado;

* Em cada input adicionar o evento `change` do angular para chamar o método `onChangeClient` desta forma -> `(change)="onChangeClient($event)"`;

* No componente `panel-info` criar uma variável para manter os dados a serem exibidos `public dataCliente: any`;

* Na função `ngOnInit` se inscrever no `main.service` no método `getClient` e no `subscribe` setar o valor recebido na variável `dataCliente`;

* Exibir a variável `dataCliente` no html `panel-info` com a tag `pre` desta forma:
```
<pre> {{ dataCliente | json }} </pre>
```

>>> 
Se tudo der certo, cada alteração feita no componente `panel-form` será mostrado no componente `panel-info`
>>>

### Desafio 2

Estilizar a página `main` para que seja mostrado os clientes com o seguinte layout:

1. Ter um topo;
2. Ter um rodapé;
3. Ter um menu lateral que acompanha a página;
4. Ter uma container para mostrar o conteúdo de cada página.

![layout](/uploads/924c71e5567ee2eefb99647d4886a12d/layout.png)