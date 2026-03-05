---
name: mustache-area-template
description: >-
  Создание HTML шаблонов областей приложения awz.smartbag с использованием Mustache.js. Навык запрашивает JSON с примерами параметров и описание внешнего вида поля для iframe, затем генерирует шаблон.
license: MIT
metadata:
  category: development
  source:
    author: zahalski.dev
    version: '1.0'
    path: mustache-area-template
---

# Mustache Area Template Builder

Этот навык выдает HTML шаблон области для iframe с рендером на Mustache.js.

## Purpose

Навык содержит в себе инструкции для создания шаблона html для областей вывода пользовательских данных.
Финальный html используется как настройка в пользовательском поле в приложении, далее эта настройка учавствует в рендере финального html с использованием mustache.js

### Процесс создания шаблона

Не добавляй дополнительных файлов в контекст и не пытайся найти доп информацию внутри проекта. 
В шаблоне можно использовать:
- bootstrap 5 для сетки; 
- font awesome 7 для иконок; 
- amcharts 4 для графиков.

1. Обязательно запросить у пользователя структуру с доступными параметрами.
2. Запросить описание внешнего вида поля, которое будет выводиться в iframe. Можно задать уточняющие вопросы для улучения результата.
3. Сгенерировать HTML шаблон с использованием Mustache синтаксиса, html, css styles, js.
4. Использовать справочник по синтаксису Mustache из references/mustache-syntax.md при необходимости.
5. Использовать примеры из assets/*.md как основу для синтаксиса.
6. Финальный шаблон это объединение: 
[общего шаблона с #FIELDS#|||шаблон данных 1|||шаблон данных 2 и т.д. (разделитель: |||)]
при рендере вместо #FIELDS# - поочередно подставляются шаблоны данных 

```js
// data - это переданные данные структуры в формате json
let ht = '';
let ht2 = '';
let k = '';
for(k in data){
    if(parent_ob.templates.hasOwnProperty(k)){
        let html_custom = Mustache.render(
            parent_ob.templates[k]['template'], data[k]
        );
        ht2 += html_custom;
    }
}
if(!ht2) ht = '<span class="awz-user-field-val">значение не указано</span>';
ht = parent_ob.templates['main'].replace("#FIELDS#", ht2);
$('#ui-entity-userfield-awz .custom-entity-userfield').html(ht);
```

если используется дополнительный добор данных то для обновления рендера используется конструкция:
```js 
window.awz_iu_entity.updateCustomHtml().then(function(data){
    window.awz_iu_entity.renderHtml(data);
}).catch(function(err){});
```

Обязательно изучи шаблоны в `assets/*.md`, для понимания структуры:
 - шаблон до первых ||| обязательно содержит #FIELDS#;
 - в каждом следующем шаблоне после ||| {{#rows}}тут элементы{{/rows}};
 - строго соблюдай регистр переменных используя именование из переданных данных;
 - для внешний ссылок не используй класс "open-smart";
 - финальная ссылка на изменение значений должна включать классы "open-smart open-change-custom".

### Ссылки на ресурсы

- `references/mustache-syntax.md` - Справочник по синтаксису Mustache.js
- `references/mustache-func.md` - Доступные дополнительные функции
- `references/mustache-close.md` - Не поддерживаемые синтаксисы и ошибки
- `references/template-syntax.md` - Справочник по синтаксису шаблонов
- `references/template-bx24.md` - Примеры получения дополнительных данных
- `assets/*.md` - Пример Готовых HTML шаблонов (настроек)
