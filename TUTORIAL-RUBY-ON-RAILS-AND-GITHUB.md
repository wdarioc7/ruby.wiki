## Este es un pequeño tutorial de github 2016 con ubuntu 14.04 y la creacion de scaffold 

creado por:DARIO CAMPAÑA
FECHA:29 DE JUNIO 2016

**tutorial de git en ubuntu**

instalar git
sudo apt-get install git-core

crear o ingresar en la carpeta q queremos clonar el
repositorio
git clone https://github.com/soulsetneuf/git-ej...

instalar git gui
sudo apt-get install gitk giggle git-cola git-gui gitg

abrir el gui de git mediante el comando, para eso
tenemos q estar en la carpeta donde clonamos el git
git gui

poner el nombre del usuario en git
git config --global user.name nombre
colocar email del usuario
git config --global user.email email

git pull origin master
para asegurarnos de que no exista ningún cambio
q nosotros no tengamos

git push origin master
subimos los cambios

para crear registros y bases de datos con scaffold
rails generate scaffold User name:string email:string
rails db:migrate
bundle exec rake db:migrate

para que siempre arranque en el index
se ejecuta en la raiz

rails g controller startup index


apt-get install ruby-dev

para hacer los formularios y las conexiones a las bases de datos

nota.en mysql se deben crear las tablas antes de hacer scaffolding

por ejemplo

CREATE DATABASE clases_de_guitarra_development;
CREATE DATABASE clases_de_guitarra_test;
CREATE DATABASE clases_de_guitarra_production;

rails g scaffold Turno alumno:string comentario:text evaluacion:integer fecha:date hora:time numero:decimal texto:text

luego de hacer el scaffold
rails db:migrate
bundle exec rake db:migrate

tipos de datos sql


    :binary
    :boolean
    :date
    :datetime
    :decimal
    :float
    :integer
    :primary_key
    :string
    :text
    :time
    :timestamp

para subir a git
git config --global user.name "wdarioc7"
git config --global user.email "wdario.c7@gmail.com"
git pull origin master
git push origin master
