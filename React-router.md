***
**npm install --save react-router@3.0.5**
***
O roteamento serve para dividir a aplicação em endereçamentos lógicos e melhorar o fluxo de usabilidades.

Ele possui diversas tags para serem usadas.

Primeiro é necessário a tag <Router> (ele é o roteador) englobando todas as rotas, e é preciso colocar o historiador (usaremos o hashHistory) que irá guardar as informações das rotas visitadas.

Redirect: para redirecionar uma rota para a outra a tag <Route> define as suas rotas e poderá renderizar um componente dentro da tag <Route> possuem essas tags:

IndexRoute: para definir uma sub-rota padrão para aquela rota.

``` jsx
<Router history={hashHistory}>
  <Route path="/">
    <IndexRoute component={Feed} />
    <Route path="novo" component={Form} />
  </Route>
  <Redirect from="*" to="/" />
  /*isso vai redirecionar qualquer tentativa de acessar uma rota que não existe, e irá mandar para a rota padrão “/”  */
</Router>
```