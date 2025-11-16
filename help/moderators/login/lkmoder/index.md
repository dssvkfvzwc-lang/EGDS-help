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
    height: auto;
    display: block;
    margin: 0 auto;
    filter: drop-shadow(0 16px 32px rgba(47,128,237,0.18));
}

.main__title {
    font-size: 32px;
    font-weight: 600;
    line-height: 1.2;
    color: #1E3A8A;
    margin: 16px 0;
}

.main__text {
    font-size: 17px;
    line-height: 1.5;
    color: #4B5563;
    max-width: 520px;
    margin: 0 auto 32px;
}

/* ===== Выделенные блоки =====*/
.block {
    background: #ffffff;
    border: 1px solid #e5e7eb;
    padding: 22px 22px;
    border-radius: 16px;
    margin: 30px 0;
    box-shadow: 0 3px 16px rgba(0,0,0,0.05);
}

.block h2,
.block h3 {
    text-align: center;
    color: #1E3A8A;
    font-weight: 600;
}

.block ul {
    margin-left: 0;
    padding-left: 20px;
}

.block li {
    margin-bottom: 6px;
    line-height: 1.4;
}

.highlight {
    background: #f1f6ff;
    padding: 4px 8px;
    border-radius: 6px;
    font-weight: 600;
    color: #1E3A8A;
}

/* ===== Поддержка ===== */
.support {
    text-align: center;
    padding: 20px;
    border-radius: 16px;
    background: #f8fbff;
    border: 1px solid #dbe7ff;
    box-shadow: 0 3px 16px rgba(0,0,0,0.05);
}
.support h2{
    color:#1E3A8A;
}
</style>

<div class=body>
<div class="container">

<!-- Блок Вводной информации -->
<div class="main">
    <img src="./images/logo.png" alt="ЕГДС: помощь и справка" class="main__logo">
    <h2 class="main__title">Справочный центр ЕГДС</h2>
    <p class="main__text">
        В этом разделе вы узнаете, как войти в Личный кабинет модератора ЕГДС.
    </p>
</div>

<!-- ОСНОВНЫЕ СВЕДЕНИЯ -->
# 📄 Основные сведения
<a id="main-info"></a>
<p>
Личный кабинет Модератора (далее — ЛК) предназначен для администрирования
шлагбаумов и ворот, установленных на придомовой территории многоквартирных домов, находящихся на обслуживании ЕГДС.
</p>


- [Основные сведения](#main-info)
- [Редактирование своей учётной записи](#edit-profile)
- [Просмотр списка модераторов](#moderators-list)
- [Добавление модератора](#add-moderator)
- [Изменение данных о модераторе](#edit-moderator)
- [Поддержка](#support)

<a id="edit-profile"></a>
## Редактирование своей учётной записи

Для настройки профиля пользователя личного кабинета Модератора необходимо в правом верхнем углу кликнуть на иконку пользователя, далее нажать Профиль.

![Нажмите «Профиль»](./images/1.png)
 
Откроется страница с настройкой Вашего профиля:

<img src="./images/2.png" alt="пример" width="320">
 

• Для внесения изменений в Ваши учетные данные (ФИО, должность и телефон), включить отображение в событиях фото с камер СРН.) требуется нажать на кнопку «Изменить»

• Для изменения пароля требуется нажать на кнопку «Изменить пароль» 


<a id="moderators-list"></a>
## Просмотр списка модераторов

Для просмотра списка пользователей необходимо в навигационном меню выбрать пункт "Клиент" -> "Модераторы"

<img src="./images/3.png" alt="пример" width="200">
 
Откроется страница "Модераторы"

![Нажмите «Модераторы»](./images/4.png)
 

<a id="add-moderator"></a>
## Добавление модератора

Для добавления модератора необходимо в списке пользователей нажать кнопку «Добавить»:

<img src="./images/5.png" alt="пример" width="320">
 
Откроется форма добавления модератора:

<img src="./images/6.png" alt="пример" width="320">
 
###Необходимо внести данные в поля:

- Почта;
- Фамилия;
- Имя;
- Отчество;
- Должность;
- Телефон;

Выбрать из выпадающего списка поля:

- Роль;
- Здание;

Активировать или декативировать флажок:

- Только чтение;
- Согласования.

После заполнения формы необходимо нажать кнопку «Сохранить» для внесения сохраненных данных, либо кнопку «Отменить» для отмены вненения данных о модераторе.

<a id="edit-moderator"></a>
 
## 	Изменение данных о модераторе

Для изменения данных о пользователе необходимо в списке пользователей нажать на логин модератора:

![Нажмите «Логин»](./images/7.png)
 
Откроется информация о модераторе:

<img src="./images/8.png" alt="пример" width="320">
 
Кнопка "Список модераторов" - возвращает на страницу со списком всех модераторов

 ![Нажмите «Информация»](./images/9.png)

Кнопка "Изменить" - открывает форму редактирования данных о модераторе

 ![Нажмите «Информация»](./images/10.png)
 
Кнопка "Заблокировать" - блокирует доступ модератора к личному кабинету.

 ![Нажмите «Информация»](./images/11.png)
 
Кнопка "Удалить" - удаляет учётную запись модератора.

 ![Нажмите «Информация»](./images/12.png)

---
<a id="support"></a>
## 📞 Поддержка


- Телефон: **8 (495) 797-96-83**  
- Почта: [support@egdsk.ru](mailto:support@egdsk.ru)  
- Время работы: **ежедневно с 08:00 до 20:00**



<a href="javascript:history.back()" class="btn-back-outline">← Назад</a> [⬆ Наверх](#top)