
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap" rel="stylesheet">

<style>
 /* ====== БАЗА СТРАНИЦЫ ====== */
.body {
    margin: 0;
    font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    color: #2B2B2B;
}

.container {
    background: radial-gradient(circle at 20% 20%, rgba(47,128,237,0.08) 0%, rgba(255,255,255,0) 60%),
                linear-gradient(180deg, #F8FAFD 0%, #FFFFFF 100%);
    max-width: 900px;
    font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    color: #2B2B2B;
    margin: 0 auto;
    padding: 40px 20px;
}

 /* ====== Первый блок ====== */
.main {
    text-align: center;
      margin: 0 auto;
}

.main__logo {
    width: 50px;
    max-width: 100%;
    height: auto;
    display: block;
    filter: drop-shadow(0 16px 32px rgba(47,128,237,0.18));
    margin: 0 auto;
}

.main__title {
    font-size: 32px;
    font-weight: 600;
    line-height: 1.2;
    color: #1E3A8A;
    margin: 16px 0 16px;
}

.main__text {
    font-size: 17px;
    line-height: 1.5;
    color: #4B5563;
    font-weight: 400;
    margin: 0 auto 32px;
    max-width: 520px;
}

/* Форма поиска (промежуточный блок) */
.search-box {
    width: 100%;
    margin: 40px auto;
    display: flex;
    justify-content: center; /* центрирует форму по горизонтали */
  }

.search-box__form {
    width: 100%;
    max-width: 500px; /* ограничиваем ширину строки */
}

.search-input {
    width: 100%;
    padding: 12px 16px;
    font-size: 16px;
    border: 1px solid #d1d5db;
    border-radius: 12px;
    box-shadow: 0 3px 10px rgba(0,0,0,0.05);
    outline: none;
    transition: all 0.2s ease;
  }

  .search-input:focus {
    border-color: #2F80ED;
    box-shadow: 0 0 0 3px rgba(47,128,237,0.2);
  }

/* ====== Блок выбора категории жителя дома (Второй блок) ====== */
.role-choice {
    text-align: center;
    margin: 0 auto;
    padding: 20px 0 20px 0;
}

.role-choice__title {
    font-size: 25px;
    font-weight: 600;
    line-height: 1.2;
    color: #1E3A8A;
    margin: 20px 0 18px;
    padding-top: 20px;
}

/* ====== Grid с карточками ====== */
.role-choice__cards {
    display: grid;
    grid-template-columns: 1fr;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    width: 100%;
    max-width: 1000px;
    margin: 0 auto;
    padding-top: 15px;
    justify-items: center;             /* чтобы карточка центрировалась, если колонка широкая */
    justify-content: center;
    box-sizing: border-box;
}

.role-choice__card {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;

    width: 100%;

    background: #FFFFFF;
    border-radius: 24px;
    text-decoration: none;
    color: #2B2B2B;
    font-weight: 600;
    font-size: 16px;
    line-height: 1.4;
    box-shadow: 0 3px 10px rgba(0,0,0,0.05);
    transition: all 0.25s ease;
}

.role-choice__card:hover{
    transform: translateY(-4px);
    box-shadow: 0 10px 24px rgba(47,128,237,0.2);
    color: #2F80ED;
}


.role-choice__image {
    width: 100px;
    height: 100px;
    margin-top: 10px;
    object-fit: contain;
    margin-bottom: 8px;
    flex-shrink: 0;
    }

.role-choice__label {
        display: block;
        padding-bottom: 10px;
        font-size: 20px;
        font-weight: 600;
        color: inherit;
    }


/* ====== Блок информации - 3ий блок ====== */

.info {
    text-align: center;
    margin: 0 auto;
    padding: 20px 0 20px 0;
}

.info__title {
    font-size: 25px;
    font-weight: 600;
    line-height: 1.2;
    color: #1E3A8A;
    margin: 20px 0 18px;
    padding-top: 20px;
    
}

.info__cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    width: 100%;
    max-width: 1000px;
    margin: 0 auto;
    padding-top: 15px;
    justify-items: center;             /* чтобы карточка центрировалась, если колонка широкая */
    justify-content: center;
    box-sizing: border-box;
}

.info__card {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;

    width: 100%;

    background: #FFFFFF;
    border-radius: 24px;
    text-decoration: none;
    color: #2B2B2B;
    font-weight: 600;
    font-size: 16px;
    line-height: 1.4;
    box-shadow: 0 3px 10px rgba(0,0,0,0.05);
    transition: all 0.25s ease;
}

.info__card:hover{
    transform: translateY(-4px);
    box-shadow: 0 10px 24px rgba(47,128,237,0.2);
    color: #2F80ED;
}

.info__image {
    width: 100px;
    height: 100px;
    margin-top: 10px;
    object-fit: contain;
    margin-bottom: 8px;
    flex-shrink: 0;
    }

.info__label {
    display: block;
    padding-bottom: 10px;
    font-size: 20px;
    font-weight: 600;
    color: inherit;
}
</style>

<div class=body>
    <div class="container">
    <!-- Блок Вводной информация -->
        <div class="main">
            <img src="./images/logo.png" alt="ЕГДС: помощь и справка" class="main__logo">
            <h2 class="main__title">Справочный центр ЕГДС</h2>
            <p class="main__text">
                Пошаговая инструкция по просмотру и анализу журнала проездов в ЕГДС
              </p>
	</div>

# Здания и помещения
# 📚 Оглавление

- [Описание раздела](#section-description)
- [Просмотр списка зданий и помещений](#building-list)
- [Просмотр списка помещений внутри здания](#room-list)
- [Просмотр и изменение информации о помещении](#room-edit)
- [Вкладки помещения](#room-tabs)
- [Добавление номера телефона](#telef)
- [Добавление автомобиля](#avto)
- [Выбор и прикрепление идентификатора](#ident)


<a id="section-description"></a>
## Описание раздела

В данном разделе приведена информация по работе со списком зданий и помещений.
В нём можно ознакомиться с тем, как:

• Просмотреть список зданий и помещений  
• Просмотреть и изменить информацию о помещении  
• Добавить новое помещение  
• Настроить идентификацию при проезде через диспетчера  


<a id="building-list"></a>
## Просмотр списка зданий и помещений

Список помещений в личном кабинете Модератора предназначен для:

• пропуска автотранспорта через диспетчера  
• управления шлагбаумом с помощью телефона, пультов, заявок  

Для просмотра списка помещений необходимо на главной странице нажать «Здания и помещения»

![](./images/1.png)

Либо: «Объект» → «Здания и помещения»

<img src="./images/2.png" alt="пример" width="160">

Отобразится список зданий, огороженных барьерами

![](./images/3.png)


<a id="room-list"></a>
## Просмотр списка помещений внутри здания

Чтобы увидеть список помещений, необходимо кликнуть на адрес здания

![](./images/4.png)

Откроется страница со списком помещений выбранного здания.


<a id="room-edit"></a>
## Просмотр и изменение информации о помещении

Для этого нажмите на название помещения


Кнопка **«Список помещений»** — возврат к списку  

![](./images/5.png)

Кнопка **«Журнал изменений»** — история  

![](./images/6.png)

Кнопка **«Экспорт помещений в Excel»** — экспорт списка
  
![](./images/7.png)

Откроется карточка помещения:

![](./images/8.png)

Кнопка "Список помещений" - Возвращает на страницу со списком всех помещений
 
 ![](./images/9.png)
 
Кнопка "Изменить" - открывает форму редактирования общей информации и параметров помещения.

![](./images/10.png)
 
Кнопка "Удалить" - удаляет помещение из списка и все связанные с ним данные (номера телефонов, госномера автомобилей, идентификаторы).

![](./images/11.png)
 
Кнопка "Журнал изменений" - отображает историю изменений данного помещения.

![](./images/12.png)
 
Кнопка "Заявки помещения" - просмотр заказанных заявок помещения и добавление заявки вручную.

![](./images/13.png)
 
Кнопка "События помещения" - открывает список событий проездов помещения.

![](./images/14.png)
 
Кнопка "Отчеты" - просмотр статистики проездов помещения.

![](./images/15.png)


<a id="room-tabs"></a>
## Вкладки помещения

• Общее  

![](./images/8.png)

• Идентификация  

![](./images/16.png)

• Лимиты  

![](./images/18.png)

• Заявки  

![](./images/19.png)

• Распознание номеров  

![](./images/20.png)

• Приложения  

![](./images/21.png)

• Домофон  

![](./images/22.png)

<a id="telef"></a>
# Добавление номера телефона
Для добавления дополнительного номера телефона нажмите кнопку "Добавить" в блоке "Телефоны" на необходимой Вам вкладке

<img src="./images/23.png" alt="пример" width="320">

Заполните поля:

- Номер
- Флажок "Открытия звонком"
- Флажок "Подача заявок"
- Флажок "Мобильное приложение"
- Флажок "Личный кабинет на сайте"
- Флажок "Только чтение в приложениях"
- Коментарии
- Лимит открываний в месяц(по умолчанию "Нет ограничений")

Далее нажмите кнопку "Сохранить" для добавления телефонного номера в систему, либо нажмите "Отмена" для отмены внесения изменений в телефонный номер

<a id="avto"></a>
# Добавление автомобиля

Для добавления дополнительного номера автомобиля нажмите кнопку "Добавить" в блоке "Автомобили" на необходимой Вам вкладке

<img src="./images/24.png" alt="пример" width="320">

Заполните поля в открывшемся окне:

- Госномер
- Марка
- Цвет
- Тип автомобиля (выберите значение в выпадающем списке поля)
- Флажок "Распознавание номера"
- Идентификатор (выберите значение в выпадающем списке поля)
- Телефон(выберите значение в выпадающем списке поля)
- Комментарий


Далее нажмите кнопку "Сохранить" для добавления автомобилоьного номера в систему, либо нажмите "Отмена" для отмены внесения изменений

<a id="ident"></a>
# Выбор идентификатора

Для выбора идентификатора нажмите кнопку "Выбрать" в блоке "Идентификаторы" на необходимой Вам вкладке

![](./images/25.png)

Выберите с помощью флажка поля с необходимым номером идентификатора 

---

## 📞 Поддержка
 
- Телефон: **8 (495) 797-96-83**  
- Почта: [support@egdsk.ru](mailto:support@egdsk.ru)  
- Время работы: **ежедневно с 08:00 до 20:00**


<a href="javascript:history.back()" class="btn-back-outline">← Назад</a> [⬆ Наверх](#top)