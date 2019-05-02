# Работа с хуками
Функционал хуков описан в файле [ts-framework/Hook.php](https://github.com/TsSaltan/ts-framework/blob/master/ts-framework/Hook.php). Хук позволяет перехватить и выполнить код в том или ином событии, список существующих событий представлен ниже.

Пример работы с хуком
```php
// Регистрация хука
Hook::register('hook.name', function(){
    // Выполнение кода во время вызова хука
});

// Этот хук выполнится один раз
Hook::registerOnce('hook.name', function(){
    // Выполнение кода...
});

Hook::register('hook.name', function(){
    // Этот хук выполнится раньше всех, т.к. 3-й аргумент - приоритет равен 0. Чем меньше значение приоритета, тем раньше будет вызван хук
}, 0);



// Вызов хука где-то в приложении
Hook::call('hook.name');
```

Другой пример
```php
Hook::register('another.hook', function(string $a, int $b){
    return $a . '-' . $b;
}, 0);

// Вызов хука и передача аргументов
Hook::call('another.hook',['a', 100], 
    function($return){
        echo 'Хук вернул значение: ';
        var_dump($return);
    },

    function($e){
        echo 'Хук вернул ошибку: ';
        var_dump($e);   
});
```

# Список хуков
## User

#### `user.login`
```php 
/**
 * @hook Авторизация пользователя
 * @param SingleUser $user Пользователь, который авторизовывается
 */
```

#### `user.register`
```php 
/**
 * @hook Регистрация пользователя
 * @param SingleUser $user Пользователь, который регистрируется
 */
```


## Template
### Dashboard
* template.dashboard.config (Template $tpl)
### Dashboard/User
* template.dashboard.user.edit (Template $tpl, array &$configTabs = ['tabName' => 'tabContent'], int &$activeTab)
* template.dashboard.user.profile (Template $tpl, SingleUser $user)