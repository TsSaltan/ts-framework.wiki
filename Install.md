# Установка приложения

 PluginInstaller::withKey('param.key') // Имя параметра - ключ, который будет сохранён в файл настроек
            ->setType('select') // Тип вводимых данных
					->setDescription("Права доступа: права, назначаемые пользователю при регистрации")
					->setDefaultValue(1)
					->setValues(array_flip(UserAccess::getArray())),

error|text|numeric|email|select