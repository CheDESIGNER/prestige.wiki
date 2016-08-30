# Welcome to the prestige wiki!

## Изменения дизайна

### Меняем размер "поиска"
Файл navs.css (строка 206)
```css
.nav.nav-filter li.search-nav .txt:focus {
width: 100px;
}
```

### Настройка логотипа в header
Файл mod.css (строка 2)
```css
/*start header*/
#header .logo {
    background: url("../images/logo.png") no-repeat;
    display: inline-block;
    width: 122px;
    height: 22px;
}
/*end header*/
```

### Убираем логотип CheDESIGNER из подвала
Файл footer.rpl удаляем код
```html
<div class="colum">
   <a class="chelogo" rel="nofollow" target="_blank" href="http://chedesigner.com"></a>
</div>
```
Между `<div>` можно вставить свой блок, например "Партнеры":

```html
<div class="colum">
   <h6>{$aLang.prest_txt_4}</h6>
      <ul>
         <li><a href="#">Партнер 1</a></li>
         <li><a href="#">Партнер 2</a></li>
         <li><a href="#">Партнер 3</a></li>
      </ul>
</div>
```