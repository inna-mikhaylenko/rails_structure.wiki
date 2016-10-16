### JS
Основная папка для JS находиться по пути :   

    Папка проекта -> app/assets/javascripts
Главный файл в котором подключаются все JS файлы:  

    Папка проекта -> app/assets/javascripts/application(.js | .js.erb | .coffee | .js.coffee)
Чтобы подключить js файл или плагин в Главном файле нужно добавить строчку:  

    //= require ИМЯ ФАЙЛА ИЛИ ПЛАГИНА без расширения
Примеры  
 
    если файл называется query.js #=> //= require query
    если файл называется query.min.js #=> //= require query.min
    если файл находится в подпапке Главной папки app/assets/javascripts/ckeditor/jobs_prefill.js.coffee #=> //= require ckeditor/jobs_pefill

_Примечание:_
_По умолчанию, в Главном файле есть строчка `//= require_tree .` - она означает что все джаваскриптовые файлы которые находяться в папке с Главным файлом (не в подпапках) будут автоматически загружены приложением_

### По итогу:  
Чтобы начать писать JS нужно создать новый файлик в папке `app/assets/javascripts` (Главная папка), назвать его по контексту кода, и добавить `require` если файл находиться в подпапке

### CSS

Основная папка для CSS находиться по пути :   

    Папка проекта -> app/assets/stylesheets
Главный файл в котором подключаются все CSS файлы:  

    Папка проекта -> app/assets/stylesheets/application(.css | .sass | .scss | .css.scss | .css.less)
Чтобы подключить css файл в Главном файле нужно добавить строчку:  

    Если Главый Файл(application) имеет расширение .css, .scss, .css.scss
    *= require ИМЯ ФАЙЛА без расширения
    Если Главый Файл(application) имеет расширение .sass
    @import "ИМЯ ФАЙЛА без расширения"
Примеры  
 
    если файл называется file.css #=> *= require file
    если файл называется file.min.css #=> *= require file.min
    если файл находится в подпапке Главной папки app/assets/stylesheets/ckeditor/file.css.scss #=> *= require ckeditor/file

_**Примечание**:_  
_По умолчанию, в Главном файле есть строчка `*= require_tree .` - она означает что все сss файлы которые находятся в папке с Главным файлом (не в подпапках) будут автоматически загружены приложением_  

_Если первым символом названия файла является ` _ ` то это означает что этот файлик описывает кусочек странички и является паршалом (partial)._  

_Если паршал находиться в подпапке и его необходимо подключить в Главном Файле то при подключении не нужно ставить ` _ `, например ` ckeditor/_partial.min.sass #=> *= require ckeditor/partial.min ` либо если главный файл имеет расширение .sass то нужно писать так: ` ckeditor/_partial.min.sass #=> @import "ckeditor/partial.min" `_

### По итогу:  
Чтобы начать писать CSS нужно создать новый файлик в папке `app/assets/stylesheets` (Главная папка), назвать его по контексту кода, и добавить `require` если файл находиться в подпапке


### IMAGES

Есть 2 типа картинок: приватные и публичные (private & public). Private используются для css файлов, а public для html файлов:

    private:
    Папка проекта -> app/assets/images/

    public:
    Папка проекта -> public/images либо public/какое-угодно-название-папки


Добавлять картинки в rails проекте нужно так:

    В .css, .scss, .css.scss, .sass
    app/assets/images/admin-loader.gif #=> background-image: asset-url('admin-loader.gif')

    В .html.erb, .html.haml, .html.slim, .slim, .haml (.slim | .html.slim самый четкий)
    public/images/admin-loader.gif #=> 
      rails (для всех): = image_tag('admin-loader.gif')
      slim: img src="#{asset_path('admin-loader.gif')}"
      haml: %img{ scr: "#{asset_path('admin-loader.gif')}" }



### HTML
Основная папка для HTML (slim | haml) находиться по пути :   

    Папка проекта -> app/views/
Главный файл (его называют layout) называеться например `app/views/layouts/application.slim` в котором описывается весь общий для всех страниц контент (DOCTYPE, head, body и подключаются главные файлы css и js, etc.) и обязательно добавляется rails tag который называется `= yield`

    Папка проекта -> app/assets/javascripts/application(.js | .js.erb | .coffee | .js.coffee)
Чтобы подключить js файл или плагин в Главном файле нужно добавить строчку:  

    //= require ИМЯ ФАЙЛА ИЛИ ПЛАГИНА без расширения
Примеры  
 
    если файл называется query.js #=> //= require query
    если файл называется query.min.js #=> //= require query.min
    если файл находится в подпапке Главной папки app/assets/javascripts/ckeditor/jobs_prefill.js.coffee #=> //= require ckeditor/jobs_pefill

_Примечание:_
_По умолчанию, в Главном файле есть строчка `//= require_tree .` - она означает что все джаваскриптовые файлы которые находяться в папке с Главным файлом (не в подпапках) будут автоматически загружены приложением_

### По итогу:  
Чтобы начать писать JS нужно создать новый файлик в папке `app/assets/javascripts` (Главная папка), назвать его по контексту кода, и добавить `require` если файл находиться в подпапке
