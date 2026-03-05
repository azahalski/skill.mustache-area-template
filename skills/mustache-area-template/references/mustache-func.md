# Доступные функции

Если функция подразумевает возврат значения в формате html, то необходимо использовать тройные скобки при выводе данных в шаблоне {{str | function}}

## uppercase
```{{str | uppercase}}```
```js 
function (str) {
    return str.toUpperCase();
}
```

## lpad
```{{str | lpad 'num' 'sep'}}```
```js 
function (str, num, sep) {
    sep = sep || " ";
    str = "" + str;
    var filler = "";
    while ((filler.length + str.length) < num) { filler += sep };
    return (filler + str).slice(-num);
}
```
## date
```{{str | date}}```
```js 
function (dt) {
    var lpad  = Mustache.Formatters.lpad,
        day   = lpad(dt.getDate(), 2, "0"),
        month = lpad(dt.getMonth()+1, 2, "0");
    return  day + "." + month + "." + dt.getFullYear();
}
```
## user
```{{{str | user}}}```
```js 
function(userId){
    return '<div data-type="awz_user" data-id="'+userId.replace(/([^\d\+])/g,'')+'" class="awz-autoload-field awz-autoload-awz_user-'+userId.replace(/([^\d\+])/g,'')+' awz-autoload-user-'+userId.replace(/([^\d\+])/g,'')+'"><div class="awz-grid-item1-wrapper">'+userId+'</div></div>';
}
```
## entitylinkstart
```{{{id | entitylinkstart 'type'}}}тут контент внутри ссылки{{{ | linkend}}}```
```js 
function(id, type){
    let href = "#";
    if(type === 'task'){
        href = '/company/personal/user/0/tasks/task/view/'+id.replace(/([^\d\+])/g,'')+'/';
    }else if(type === 'user'){
        href = '/company/personal/'+type+'/'+id.replace(/([^\d\+])/g,'')+'/';
    }else if(type === 'group'){
        href = '/workgroups/'+type+'/'+id.replace(/([^\d\+])/g,'')+'/';
    }else if(type.indexOf('dynamic_')>-1){
        href = '/crm/type/'+type.replace('dynamic_','')+'/details/'+id.replace(/([^\d\+])/g,'')+'/';
    }else if(type.indexOf('rpa_')>-1){
        href = '/rpa/item/'+type.replace('rpa_','')+'/'+id.replace(/([^\d\+])/g,'')+'/';
    }else if(type === 'smart_invoice'){
        href = '/crm/type/31/details/'+id.replace(/([^\d\+])/g,'')+'/';
    }else if(['deal','lead','company','contact','quote'].indexOf(type)>-1){
        href = '/crm/company/details/'+id.replace(/([^\d\+])/g,'')+'/';
    }else if(type.indexOf('list_')>-1){
        href = '/company/lists/'+type.replace('list_','')+'/element/0/'+id.replace(/([^\d\+])/g,'')+'/';
    }
    if(href!=='#'){
        href = 'https://'+BX24.getDomain()+href;
    }
    return '<a href="'+href+'" data-ent="'+type+'" data-id="'+id+'" class="open-smart">';
}
```
## linkend
```{{{ | linkend}}}```
```js 
function(){
    return "</a>";
}
```
## mtohour
```js 
function(minutes){
    minutes = parseInt(minutes);
    if(isNaN(minutes)) return "0ч. 0м.";
    return Math.floor(minutes/60)+'ч. '+(minutes % 60) + 'м.'
}
```