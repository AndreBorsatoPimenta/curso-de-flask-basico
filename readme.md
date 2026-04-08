# curso flask 

## Flask web app basico
# Bibliotecas ultilizadas:
1. Flask
2. render_template
3. request
4. redirect
5. session
6. flash
7. url for
* comando de importação para elas sendo:
    * "from flask import Flask, render_template, request, redirect, session, flash, url for"
### explicação
* quando o texto esta __assim__ ele na verdade esta com "__" em ambos os lados do texto
### importaçao do flask
* importação da biblioteca flask "from flask import Flask"
* instalação do flask "pip install flask"  
    instalar versão expecifica "pip install flask==(numero da versão)
    1. "~=": versão compatível - pode ser qualquer versão mais atual que não quebre compatibilidade com a definida
    2. "==": versão exata - define uma versão fixa que deve ser instalada (como vimos no vídeo).
    3. "!=": exclusão de versão - define a versão que não é para instalar, pegando assim a mais atual sem ser a definida.
    4. ">=", "<=": versão maior ou igual e menor ou igual - ajuda a restringir versões, inclusive a definida.
    5. ">", "<": versão maior ou menor - ajuda a restringir versões, excluindo a definida.
* criando variavel do app 
  "from flask import Flask
  app = Flask(__name__)
  app.run()"
### Criaçao de rotas
* criando rota para aplicação "@app.route('/inicio')" ficando como (servidor local)/inicio
* definindo função para a rota 
  "@app.route('/inicio')
   def ola():
     return '<"h1">Olá Mundo!</"h1">'"
* importando HTML como rota é necessario a importaçao da funçao do flask de render_templates para pegar os arquivos na pasta templates dentro do app:
    from flask import Flask, render_template

    app = Flask(__name__)

    @app.route('/inicio')
    def ola():
        return render_template('"nome do site".html')
    app.run()
### textos dinamicos:
(parte do HTML)
<!-- código omitido -->

    <h1>{{ titulo }}</h1>
<!-- código omitido -->
(codigo rotas)
<!-- código omitido -->

    @app.route('/inicio')
    def ola():
        return render_template('lista.html', titulo='Jogos')

    app.run()

* deixando mais orientada ao objeto:

(classes)
<!-- código omitido -->

class Jogo:
    def __init__(self, nome, categoria, console):
        self.nome=nome
        self.categoria=categoria
        self.console=console

<!-- código omitido -->

(Rotas)
<!-- código omitido -->

@app.route('/inicio')
def ola():
    jogo1= Jogo('Tetris', 'Puzzle', 'Atari')
    jogo2= Jogo('God of War', 'Rack n Slash', 'PS2')
    jogo3= Jogo('Mortal Kombat', 'Luta', 'PS2')
    lista = [jogo1, jogo2, jogo3]
    return render_template('lista.html', titulo='Jogos', jogos=lista)

app.run()

* Filtros para os  templates:
<!-- código bonus -->
    upper: colocar os caracteres em caixa alta; EX.: "<h1>{{  titulo.upper()  }}</h1>"
    round: arredondar números;
    trim: remover espaços do início e do fim do texto;
    default('texto exibido por padrão') - quando queremos mostrar algo, caso a variável esteja vazia ou nula.
<!-- código bonus -->
### Finalizaçao:
<!-- código da parte HTML -->
    <thead>
        <tr>
            <th>Nome</th>
            <th>Categoria</th>
            <th>Console</th>
        </tr>
    </thead>
    <tbody>
    {% for jogo in jogos %}    
                    <tr>
                        <td>{{ jogo.nome }}</td>
                        <td>{{ jogo.categoria }}</td>
                        <td>{{ jogo.console }}</td>
                    </tr>
    {% endfor %}
    </tbody>
<!-- código da parte HTML -->
<!-- código da parte python -->
    from flask import Flask, render_template

    app = Flask(__name__)

    class Jogo:
        def __init__(self, nome, categoria, console):
            self.nome = nome
            self.categoria = categoria
            self.console = console

    @app.route('/inicio')
    def ola():
        jogo1 = Jogo('Tetris', 'Puzzle', 'Atari')
        jogo2 = Jogo('God of War', 'Hack n Slash', 'PS2')
        jogo3 = Jogo('Mortal Kombat', 'Luta', 'PS2')
        lista = [jogo1, jogo2, jogo3]
        return render_template('lista.html', titulo='Jogos', jogos=lista)

    app.run()
<!-- código da parte python -->
### Definindo segundas rotas
* segunda rota de criaçao definida:
    "@app.route('/novo')
    def novo():
    return render_template('novo.html', titulo='Novo Jogo')"
* criaçao do formulario flask:
<!-- código da parte HTML -->
    "<form action="/criar" method= "post">
        <!-- Código omitido… -->
    </form>"
<!-- código da parte HTML -->
<!-- código da parte python -->
   "from flask import Flask, render_template, request

    @app.route('/criar')
    def criar():
    class Jogo:
    def __init__(self, nome, categoria, console):
    self.nome=nome
    self.categoria=categoria
    self.console=console

    jogo1 = Jogo('Tetris', 'Puzzle', 'Atari')
    jogo2 = Jogo('God of War', 'Hack n Slash', 'PS2')
    jogo3 = Jogo('Mortal Kombat', 'Luta', 'PS2')
    lista = [jogo1, jogo2, jogo3]

    app = Flask(__name__)

    @app.route('/inicio')
    def ola():
    return render_template('lista.html', titulo='Jogos', jogos=lista)
    @app.route('/criar')
    def criar():
    nome = request.form['nome']
    categoria = request.form['categoria']
    console = request.form['console']
    jogo = Jogo(nome, categoria, console)
    lista.append(jogo)
    return render_template('lista.html', titulo='Jogos', jogos=lista)"
<!-- código da parte python -->
### Corrigindo algumas coisas do codigo:
    1. Mudança dentro da rota de criar para permitir metodo POST: "@app.route('/criar', methods=['POST',])"
    2. Ativando debug no codigo mudando no app.run: "app.run(debug = True)"
    3. Mudando nome da rota inicial pra padra: "
         @app.route('/')
         def index():
         return render_template('lista.html', titulo='Jogos', jogos=lista)"
### rezumindo:
<!-- código da parte HTML -->
"    inicio do html...

    <form action="/criar" method="post">
            <fieldset>
            <div class="form-group">
                <label for="nome">Nome</label>
                <input type="text" id="nome" name="nome" class="form-control">
            </div>
            <div class="form-group">
                <label for="categoria">Categoria</label>
                <input type="text" id="categoria" name="categoria" class="form-control">
            </div>
            <div class="form-group">
                <label for="console">Console</label>
                <input type="text" id="console" name="console" class="form-control">
            </div>
            <button type="submit" class="btn btn-primary btn-salvar">Salvar</button>
            </fieldset>
        </form>

    final do html..."
<!-- código da parte HTML -->
<!-- código da parte python -->
    "from flask import Flask, render_template, request

    class Jogo:
        def __init__(self, nome, categoria, console):
            self.nome = nome
            self.categoria = categoria
            self.console = console

    jogo1 = Jogo('Tetris', 'Puzzle', 'Atari')
    jogo2 = Jogo('God of War', 'Hack n Slash', 'PS2')
    jogo3 = Jogo('Mortal Kombat', 'Luta', 'PS2')
    lista = [jogo1, jogo2, jogo3]

    app = Flask(__name__)

    @app.route('/')
    def index():
        return render_template('lista.html', titulo='Jogos', jogos=lista)

    @app.route('/novo')
    def novo():
        return render_template('novo.html', titulo='Novo Jogo')

    @app.route('/criar', methods=['POST',])
    def criar():
        nome = request.form['nome']
        categoria = request.form['categoria']
        console = request.form['console']
        jogo = Jogo(nome, categoria, console)
        lista.append(jogo)
        return redirect('/')

        app.run(debug=True)"
<!-- código da parte python -->
### compactanto codigo HTML:
```python
    <!DOCTYPE html>
    <html>
    <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Jogoteca</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='bootstrap.css') }}">
    </head>
    <body>
    <div class="container">
    <div class="page-header">
    <h1>{{ titulo }}</h1>
    </div>

    {% block conteudo %}{% endblock %}

    </div>
    </body>
    </html>
Mudança nos HTML antigos:
Lista:
    "{% extends "template.html" %}
    {% block conteudo %}
            <table class="table table-striped table-responsive table-bordered">
                <thead class="thead-default">
                    <tr>
                        <th>Nome</th>
                        <th>Categoria</th>
                        <th>Console</th>
                    </tr>
                </thead>
                <tbody>
                    {% for jogo in jogos %}
                    <tr>
                        <td>{{ jogo.nome }}</td>
                        <td>{{ jogo.categoria }}</td>
                        <td>{{ jogo.console }}</td>
                    </tr>
                    {% endfor %}

                </tbody>
            </table>
    {% endblock %}"
Novo:
    "{% extends "template.html" %}
    {% block conteudo %}
        <form action="/criar" method="post">
            <fieldset>
            <div class="form-group">
                <label for="nome">Nome</label>
                <input type="text" id="nome" name="nome" class="form-control">
            </div>
            <div class="form-group">
                <label for="categoria">Categoria</label>
                <input type="text" id="categoria" name="categoria" class="form-control">
            </div>
            <div class="form-group">
                <label for="console">Console</label>
                <input type="text" id="console" name="console" class="form-control">
            </div>
            <button type="submit" class="btn btn-primary btn-salvar">Salvar</button>
            </fieldset>
        </form>
    {% endblock %}"
* URL dinamicas:
    "<link rel="stylesheet" href="{{ url_for('static', filename='bootstrap.css') }}">"
    ""url for()" procura o local do arquivo"
```
### URL dinamicas:
    "<link rel="stylesheet" href="{{ url_for('static', filename='bootstrap.css') }}">"
    ""url for()" procura o local do arquivo"
### criação de login e autenticaçao

* redirecionamento para autenticação:
```python
    <!-- código omitido -->

    <h1>Faça seu login</h1>
    <form method="POST" action="/autenticar">

    <!-- código omitido -->
```

### criação de senha para usuario:

```python

@app.route('/autenticar', methods=['POST', ])
def autenticar():
    if '"senha de usuario"' == request.form['senha']:
        session['usuario_logado'] = request.form['usuario']
          flash(session['usuario_logado'] + 'logado com sucesso!')
        return redirect('/')
    else:
          flash('Usuário não logado.')
        return redirect('/login')

app.run(debug=True)
```
* secret key para maior segurança:
```python

app = Flask(__name__)
app.secret_key = 'alura'

```
### mensagem para login:
* ### LOGIN.HTML

```python
    "código omitido"

{% with messages = get_flashed_messages() %}
            {% if messages %} 
                <ul id="messages" class="list-unstyled">
                {% for message in messages %}
                    <li class="alert alert-success">{{ message }}</li>
                {% endfor %}
                </ul>
            {% endif %}
        {% endwith %}

    "código omitido"
```
* ### TEMPLATE.HTML


```python
     "código omitido"

{% with messages = get_flashed_messages() %}
            {% if messages %} 
                <ul id="messages" class="list-unstyled">
                {% for message in messages %}
                    <li class="alert alert-success">{{ message }}</li>
                {% endfor %}
                </ul>
            {% endif %}
        {% endwith %}

     "código omitido" 
```

* "message" == "Usuário não logado!"

* ### Rota de logout

```python
    "código omitido"

    @app.route('/logout')
    def logout():
        session['usuario_logado'] = None
        flash('Logout efetuado com sucesso!')
        return redirect('/')

    app.run(debug=True)
```
## flask web app avançado