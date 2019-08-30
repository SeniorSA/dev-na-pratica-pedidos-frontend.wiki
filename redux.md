# O que é Redux?
Redux é basicamente uma biblioteca para gerenciar estados globais da sua aplicação.

Enquanto o state de um componente diz sobre aquele específico escopo, há casos em que você precisará compartilhá-lo entre diferentes componentes, que podem estar em diversos níveis da hierarquia.

O Redux resolve esse problema utilizando estados globais: actions que serão disparadas, reducers que irão modificar o estado conforme necessário e stores para gerenciar tudo isso.

![redux](https://miro.medium.com/max/919/1*BcmtHcMHN6PT7IniIWniHg.png)

Para realizar tal fluxo, o Redux depende de 4 partes:

* **Store:** É o container que armazena e centraliza o estado geral da aplicação. Ela é imutável, ou seja, nunca se altera, apenas evolui.

>>>
Podemos ter apenas uma Store por aplicação, ou seja, ela é a Única Fonte de Verdade (Single Source of Truth).
>>>

* **Actions:** São fontes de informações que são enviadas da aplicação para a Store. São disparadas pelas Action Creators, que são simples funções que ao serem executadas, ativam os Reducers.

* **Reducers:** Recebem e tratam as informações para que sejam ou não enviadas à Store.

* **Conexão dos componentes ao Redux:** Para poderem se inscrever à evolução de estados da Store ou disparar eventos para evoluí-la.

[Site Oficial do Redux](https://redux.js.org)

# Mas por quê o Redux tá ai mesmo?
Enquanto uma aplicação cresce, passamos a perceber que a maioria dos nossos componentes é stateless, ou seja: não possuíam nem state local, quanto mais um global! Com isso só aumentarmos a complexidade sem necessidade e os componentes começam a virar pesadelo.

Conforme sua aplicação cresce, eventualmente você verá a necessidade de compartilhar estados entre componentes e verá que há um certo trabalho para fazer isso de forma correta.

# Quando a bagunça começa a aumentar
Para resolver o problema de comunicação muitas vezes começamos a subir o `state` do filho para o pai e tudo funciona perfeitamente, **#SoQueNao**.
 
Essa abordagem de subir o gerenciamento de estado para um componente pai de todos funciona até certo ponto: você não vai querer re-renderizar a aplicação inteira sem que haja necessidade, há demandas de escopos menores e por aí vai.

# Implementando no Angular
No angular temos uma biblioteca que nos fornece toda a estrutura que é o `NgRx`.
O NgRx Store fornece gerenciamento de estado reativo para aplicativos angulares inspirados no Redux.

[Site oficial do NgRx](https://ngrx.io)

### Instalando e configurando no projeto o NgRx

* **Instalação**

```bash
npm i @ngrx/store -S
```

* **Configurando no projeto**

>>>
Primeiro necessitamos criar as actions
>>> 

```typescript
import { Action } from '@ngrx/store';
 
export enum ActionTypes {
  Increment = 'CounterIncrement',
  Decrement = 'CounterDecrement',
  Reset = 'CounterReset',
}
 
export class Increment implements Action {
  readonly type = ActionTypes.Increment;
}
 
export class Decrement implements Action {
  readonly type = ActionTypes.Decrement;
}
 
export class Reset implements Action {
  readonly type = ActionTypes.Reset;
}
```

>>>
E também um reducer
>>>

```typescript
import { Action } from '@ngrx/store';
import { ActionTypes } from './counter.actions';
 
export const initialState = 0;
 
export function counterReducer(state = initialState, action: Action) {
  switch (action.type) {
    case ActionTypes.Increment:
      return state + 1;
 
    case ActionTypes.Decrement:
      return state - 1;
 
    case ActionTypes.Reset:
      return 0;
 
    default:
      return state;
  }
}
```

>>>
Agora podemos criar um nó na store e vincular ao reducer
>>>

```typescript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
 
import { AppComponent } from './app.component';
 
import { StoreModule } from '@ngrx/store';
import { counterReducer } from './counter.reducer';
 
@NgModule({
  declarations: [AppComponent],
  imports: [
    BrowserModule,
    StoreModule.forRoot({ count: counterReducer })
  ],
  providers: [],
  bootstrap: [AppComponent],
})
export class AppModule {}
```
