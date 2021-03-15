# **Documentação da Aplicação COVIDA (Chelas Open VIDeogame Application)**

 ### O objetivo do trabalho prático da cadeira de Programação de Internet consiste no desenvolvimento da aplicação web COVIDA que apresenta ao utilizador uma interface gráfica. Esta permite pesquisar jogos, fornecidos pela API externa IGDB, assim como algumas informações relevantes à cerca dos mesmos. Tendo os jogos pretendidos, esta aplicação dá a opção ao utilizador de os agrupar em grupos, bem como fazer a gestão dos mesmo como desejar.

## Tecnologias Abordadas
 
 Neste projeto utilizou-se para projetar o back-end:
- Javascript como linguagem de programação para back-end;
- Express para estabelecer ligação entre o cliente e o servidor web;
- Passport para criação dinâmica de vários utilizadores e respetica autenticação;
- Node fetch para realização de pedidos http a uma base de dados;
- Template handlebars para implementação de conteúdo HTML de forma dinâmica através de objetos de parametrização javascript;
- BootStrap e CSS para a personalização do estilo dos documentos HTML;
- ElasticSearch para utilização de uma base de dados externa e dinâmica de armazenamento de dados criados pela aplicação.

## Estrutura da Aplicação
A aplicação está dividida em vários módulos estruturais com dependências entre si, onde cada um tem um papel diferente contribuindo para o funcionamento da aplicação.

![image](https://user-images.githubusercontent.com/44440125/105192329-e2b47580-5b2f-11eb-89b3-7e135f498086.png)

- **covida-server** - É o ponto de entrada da aplicação COVIDA, onde são inicializadas as várias dependências das tecnologias usadas, assim como a configuração de middlewares que intersetam a aplicação. É neste módulo que se lança o servidor que fica à escuta de uma possivel ligação no porto 8080.

- **router** - Este módulo é fruto de uma decisão tomada pelo grupo, onde se preferiu fazer uma separação das funcionalidades que o server propõem (apresentadas a cima) da lista de endpoints para as várias rotas da aplicação, assim como das várias dependências dos módulos que são chamados em router. 

- **covidaUI** - São implementadas todas as operações que são disponibilizadas ao utilizador na interface gráfica. Aqui é também escrita a função de tratamento de erros *errorHandlerUI* e as várias funções que chamam os ficheiros handlebars consoante a rota que se escolheu no router para a ação pretendida.

- **covida-web-api** - É o módulo que atende os pedidos HTTP que chegam do router, tendo o objetivo de extrair a informação destes pedidos e invocar a implementação interna que aplicação queira fazer com os dados. Esta é independente do módulo covidaUI e não é apresentado ao utilizador, sendo utilizado para garantir o bom funcionamento da aplicação do ponto de vista dos administradores.

- **covida-services** - Este módulo faz a implementação lógica da aplicação, ligando o atendimento de pedidos HTTP vindos quer da covida-web-api quer da covidaUI aos respetivos módulos que tratam das diferentes bases de dados. Este garante também que chegaram os argumentos corretos que devem ser passados ás funções dos módulos auth-db, igdb-data e covida-db.

- **igdb-data** - Módulo que permite interagir com a base de dados IGDB que possui os vários jogos apresentados ao utilizador, bem como receber informações relevantes de cada um. Aqui são tratados os parâmetros recebidos da nossa aplicação prevendo eventuais erros.

- **covida-db** - É o módulo que faz a construção dos dados da nossa aplicação que são colocados na nossa base de dados do ElasticSearch, sendo este o reponsável pela interação (*fetch*) direta com esta. O módulo garante a coerência de todos os parâmetros passados pelo utilizador, colocando restrições no ato da utilização da aplicação.

- **auth-db** - Segue a mesma estrutura de covida-db adicionando as operações de login, logout e register. As restantes operações são métodos auxiliares chamados em covidaUI que permitem criar uma dinâmica de sessão de utilizador.

## Análise dos Módulos Implementados 

### **covida-server**
Este módulo segue a estrutura proposta pela aplicação desenvolvida nas aulas, com a exceção de que este irá chamar o módulo router através de require. 

```javascript
const router = require('./router.js')()
```
### **router**
Neste módulo existe uma divisão dentro das rotas usadas na aplicação para facilitar a distinção entre os endpoints da covida-web-api e covidaUI. Apesar de não se ter usado a API para introdução da interface gráfica, mantêve-se as rotas desta e o seu funcionamento, sendo que estas estão identificadas por */api/* , como se vê no exemplo, e as outras por */covida/*.

```javascript
router.get('/api/covida/games', covidaApi.getMostPopularGames)
router.get('/covida/games/popularGames', covidaUI.getMostPopularGames)
```

Em relação às rotas da covidaUI, são introduzidas rotas especificas para o preenchimento de formulários pelo utilizador, onde este precisa de introduzir informação para a realização de uma operação. Estas rotas seguem a regra de apenas identificarem a ação do formulário:

```javascript
router.get('/covida/specificGameForm', covidaUI.getSpecificGameForm)
router.get('/covida/groupForm', covidaUI.editGroupForm)
```
Exemplo - Procurar por um jogo específico introduzindo o seu nome:

![Capturar](https://user-images.githubusercontent.com/44440125/105193657-a0d7ff00-5b30-11eb-9d6b-6421a6c5acb0.JPG)

Ainda dentro dos métodos que são chamados pela covidaUI, quando estes utilizam apenas a base de dados IGDB é colocado o identificador */games/*, quando usam apenas a base de dados da aplicação, ou seja do ElasticSearch, */groups/* e quando acedem a ambas as bases de dados utiliza-se o identificador */groups/games/*.

```javascript
router.get('/covida/games/specificGame', covidaUI.getSpecificGame)
router.post('/covida/groups/games/gameToGroup', covidaUI.addGameToGroup)
router.get('/covida/groups/allGroups', covidaUI.listAllGroups)
```
Por fim, as rotas responsáveis por operações de autenticação são representadas por */auth/*.

```javascript
router.post('/covida/auth/login', covidaUI.login)
```
### **covidaUI**

Este módulo é determinante para a dinâmica da interface gráfica apresentada ao utilizador. Todas as operações implementadas são responsáveis por renderizar a resposta dos pedidos do utilizador para as respetivas páginas de handle bars com a informação necessária.
É importante salientar que para se conseguir atualizar corretamente tanto o documento que se refere a todos os grupos existentes não especificados por utilizador, com o documento que contém os utilizadores e respetivos grupo no ElasticSearch, teve que se adicionar métodos auxiliares colocados em auth-db. Estes permitem o encadeamento das operações já implementadas sem autenticação com as operações que recebem um user-id. Com esta abordagem temos dois documentos que apresentam diferentes informações relevantes atualizados.

Exemplo de encadeamento de uma operação de covidaUI:
```javascript
function editGroup(req, res) {
        const groupId = req.body.group_id
        const name = req.body.name
        const description = req.body.description
        covidaServices.editGroup(groupId, name, description).then(body => {
            covidaServices.editGroupAuth(req.user._id, body).then(() => {
                res.status = 200
                res.redirect('/covida/groups/allGroups')
            })
        }, err => errorHandlerUI(err, req, res))
    }
```
### **covida-web-api**

Embora não seja apresentado ao utilizador os métodos apresentados neste módulo têm todos a mesma estrutura que corresponde ao atendimento de um pedido HTTP:  
1. Extrair parâmetros (necessário saber onde estão, combinados no pedido HTTP)
2. Invocar o serviço (Interface do serviço que estará implementada no service)
3. Enviar resposta

```javascript
 function getSpecificGame(req, res, next) {
        // (1)
        const urlPathname = urlParse(req.url, true)
        const {
            query
        } = urlPathname //assim obtem-se so a propriedade pathname do URL
        const gameName = query.game_name
        //(2 e 3)
        covidaServices.getSpecificGame(gameName).then(body => niceHandler(body, res), err => errorHandler(err, res))
    }
```

### **covida-services**
Como já explicado anteriormente neste módulo é apenas implementado funções que redirecionam para os restantes módulos consoante a ação que se quer realizar. 

Exemplo de algumas implementações dos métodos:
```javascript
function getSpecificGame(gameName) {
    return igdbData.getSpecificGame(gameName)
}
function createGroup(name, description) {
    return covidaDB.createGroup(name, description)
}
function createGroupAuth(userId, group) {
    return authDB.createGroupAuth(userId, group)
}
```
### **igdb-data**
Este módulo serve apenas para fazer pedidos para a API externa IGDB a partir do URL base *http://api.igdb.com/v4/games*, onde se filtra qual a informação que se pretende adquirir através do body do pedido e verifica eventuais erros vindos do utilizador.

Exemplo de uma filtração de informação e respetivo tratamento de erros:
```javascript
function getSpecificGame(gameName) {
        const options = {
            method: 'POST',
            headers: {
                'Accept': 'application/json',
                'Client-ID': 'on14knlc3p3r0v7685dtfnbysr3a85',
                'Authorization': 'Bearer 7xhf2wk9wzvbefsed7p6hp590hofk5',
            },
            body: `fields name,rating,total_rating,url,rating_count; search "${gameName}";`
        }

        if (gameName === null || gameName === "" || gameName === undefined) {
            return Promise.resolve({
                code: 400,
                message: "Bad Request: Missing Game Name"
            })
        }
        ...
}
```
### **covida-db** 
Já neste módulo temos todos os pedidos que são precisos realizar para a construção da informação da nossa aplicação que será submetida na nossa base de dados externa. O documento que identifica esta submissão, é representado pelo URL base *http://localhost:8080/groups*.

A implementação das várias operações segue uma estrutura semelhante, sendo a ação de editar um grupo um exemplo mais completo, uma vez que este tem a necessidade de recorrer à operação *getSpecificGroup* para conseguir alterar o próprio grupo.

```javascript
function editGroup(groupId, name, description) {

        if (name === "" || description === "" || name === undefined || description === undefined) {
            return Promise.reject({
                code: 400,
                message: "Bad Request: Missing Group Name or Group Description"
            })
        }

        const url = baseUrl + '/_doc' + `/${groupId}` + '?refresh=wait_for'

        return getSpecificGroup(groupId).then(group => {

            group.name = name
            group.description = description

            const options = {
                method: 'PUT',
                headers: {
                    'Content-type': 'application/json'
                },
                body: JSON.stringify(group)
            }
            return fetch(url, options).then(res => res.json()).then(body => ({
                id: body._id,
                result: body.result,
                name: name,
                description: description
            }))
        })
    }
```
### **auth-db**
Este módulo é muito semelhante aos dois módulos anteriormente descritos, onde este é direcionado para o tratamento da base de dados que já possuí os utilizadores incritos na aplicação COVIDA. Os métodos implementados nos outros módulos são adaptados ao utilizador, adicionado userId para se conseguir filtrar por utilizador.
O grupo decidiu criar os métodos *listAllUSers*, *getSpecificUserAuth* e *removeGroupAuth*. Os dois primeiros são usados como operações auxiliares a outros métodos onde é preciso obter todos os utlizadores ou apenas um utilizador em específico. O último método foi criado para adicionar uma funcionalidade à API, em que o utilizador tem oportunidade de apagar a sua conta da aplicação. 

```javascript
function listAllUsers() {
        const url = usersUrl + '/_search'

        const options = {
            method: 'GET',
            headers: {
                'Content-type': 'application/json'
            },
        }
        return fetch(url, options).then(res => res.json()).then(body => {
            return body.hits.hits
        })
    }
```
As operações de autenticação são feitas aqui, onde se pretende destacar a função *getUser* que é usada na função de *deserializeUser* que é implementada no módulo *router*, permitindo a criação uma sessão para um utilizador que é representado por um objecto com as propriedades id, fullname, username, password e os seus grupos (groups).

```javascript
function getUser(userId) {
        const url = `${usersUrl}/_doc/${userId}?refresh=true`
        const options = {
            method: 'GET',
            headers: {
                'Content-type': 'application/json'
            }
        }

        return fetch(url, options).then(res => res.json()).then(body => {
            return {
                '_id': body._id,
                'fullname': body._source.fullname,
                'username': body._source.username,
                'password': body._source.password,
                'groups': body._source.groups,
                //OU
                //...body._source
            }
        })
    }
```
## Instruções de Arranque da Aplicação COVIDA

1. Fazer git clone do repositorio 
2. Iniciar cmd na pasta do repositorio e correr o comando "npm install" 
3. Iniciar ElasticSearch na mesma cmd 
4. Numa segunda cmd na pasta do repositorio correr o comando "curl -X PUT http://localhost:9200/groups" e o comando "curl -X PUT http://localhost:9200/users"
5. Ainda na segunda cmd correr o comando "npm start" 
6. Pesquisar no motor de busca "http://localhost:8080/"
