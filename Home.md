**# Exemplo de Servido com nodejs**
para criar rotas basta inserir novos dados no array responses no arquivos router.js e criar a página html dentro do src

* responses['/'] = fs.ReadStream(__dirname + "/src/index.html")
* responses['/contato'] = fs.ReadStream(__dirname + "/src/contato.html")
* responses['/404'] = fs.ReadStream(__dirname + "/src/404.html")

**responses['rota/'] = fs.ReadStream(__dirname + "/src/pagina_correspondente_no_diretorio_src.html")**

app.js:

const http = require("http")
const routers = require("./routers")
let readStream


const server = http.createServer(function(req, res) {

    routers.router(req, res)

})


server.listen(3000, function() {
    console.log("Servidor rodando na porta 3000")
})



routers.js:

const fs = require("fs")
const responses = []
let url

exports.router = function(req, res) {

    url = req.url
    
    responses['/'] = fs.ReadStream(__dirname + "/src/index.html")
    responses['/contato'] = fs.ReadStream(__dirname + "/src/contato.html")
    responses['/404'] = fs.ReadStream(__dirname + "/src/404.html")

    readStream = responses[url] || responses['/404']

    readStream.on('open', function () {
        readStream.pipe(res)
    })

}




