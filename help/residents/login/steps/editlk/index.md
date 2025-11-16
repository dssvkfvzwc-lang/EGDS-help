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
    width:100%;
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
                Добро пожаловать в центр поддержки ЕГДС! Выберите категорию, чтобы найти нужную инструкцию 👇
              </p></div>

# ⚙️ Как изменить данные в Личном кабинете

Если вам необходимо **изменить данные** в личном кабинете ЕГДС — например, номер телефона или государственный номер автомобиля — это можно сделать двумя способами:  
через сайт [https://egdsk.ru](https://egdsk.ru) 🖥 или по телефону горячей линии 📞.  

- [Изменить личные данные](#section-description)
- [Изменение номера телефона](#building-list)
- [Способ 1. Через сайт ЕГДС](#building-list)
  - [Уведомления](#building-list1)
- [Способ 2. По телефонному звонку](#room-edit)
- [Изменение государственного номера автомобиля](#room-buttons)
- [Советы](#room-tabs)

<a id="section-description"></a>
---

## Изменить личные данные
1. Перейдите на сайт 👉 [https://egdsk.ru](https://egdsk.ru)
2. Войдите в свой **Личный кабинет**
3. Нажмите на значок Вашего профиля в правом верхнем углу
4. Отредактируйте Ваши данные:

<img src="./images/5.png" alt="пример" width="320">

На экране отобразится окно "Измените данные Вашего персонального профиля"

Поля для внесения изменений:

- Фамилия
- Имя
- Отчество
- Почта
- Кнопка "Изменить пароль"
- Кнопка "Сохранить" - для внесения изменений
- Кнопка "Закрыть" - закроет окно "Измените данные Вашего персонального профиля"

Кнопка "Изменить пароль" позволяет внести изменения в Ваши учетные данные. Для этого заполните поля:
- необходимо ввести новый пароль
- поддтвердить его
- нажать кнопку "Сохранить" для сохранения нового пароля или нажать кнопку "Отмена" для отмены внесенных изменений

<img src="./images/6.png" alt="пример" width="320">


## 📱 Изменение номера телефона

### 🖥 Способ 1. Через сайт ЕГДС

1. Перейдите на сайт 👉 [https://egdsk.ru](https://egdsk.ru)
2. Войдите в свой **Личный кабинет**
3. В блоке **«Запрос, неисправности, помощь, информация»** нажмите **«Создать»** 📝  

<img src="./images/2.png" alt="пример" width="320">

---

### 🧩 Заполнение формы запроса

В открывшемся окне формы запроса укажите:

- **Адрес** — выберите из выпадающего списка.
- **Тему запроса** — например: *Изменение номера телефона*
- **Сообщение** — напишите, какие изменения необходимо внести в личный кабинет.  

<img src="./images/1.png" alt="пример" width="320">

Далее нажмите кнопку "Отправить" для отправки запроса

После отправки:

- Ваш запрос будет **передан в работу профильным специалистам** 👩‍💻  
- В Личном кабинете можно **отслеживать статус обработки** и при необходимости **задать вопросы** в чате поддержки 💬

Для этого:

- Нажмите на иконку "Профиль" в правом верхнем углу
- Выберите пункт "Уведомления"
Откроется окно "Уведомления"
<a id="building-list1"></a>
##Уведомления
<img src="./images/3.png" alt="Уведомления">
С помощью уведомлений Вы сможете отслеживать:

- Подписку
- Уведомления
- Нарушения
- Запросы
- Смену тарифа
- Информацию о балансе
- Открытие барьера Диспетчером
- Открытие барьера по ПИН
- Изменение постоянного ПИН-Кода

Данные уведомления можно получать тремя способами:

- Email
- Telegram
- Push

Для этого выберите с помошью флажков необходимые пункты в столбцах:

- Email
- Telegram
- Push

Далее нажмите кнопку "Сохранить" для внесения изменений в окне "Уведомления"

---
<a id="room-edit"></a>
### ☎️ Способ 2. По телефонному звонку

Если условия вашего адреса позволяют, можно внести изменения по телефону:

📞 **Позвоните на горячую линию ООО «ЕГДС»:**  
**8 (495) 797-96-83**

⏰ **Режим работы:** ежедневно с 08:00 до 20:00 (без выходных)

> ⚠️ **Важно:** звонить нужно **только с зарегистрированного в системе номера телефона** — это необходимо для подтверждения личности и защиты ваших данных.

---
<a id="room-buttons"></a>
## 🚗 Изменение государственного номера автомобиля

### 🖥 Через сайт ЕГДС

1. Перейдите на сайт 👉 [https://egdsk.ru](https://egdsk.ru)
2. Войдите в свой **Личный кабинет**.
3. Зайдите в раздел **«Запрос»** ⚙️  
4. В блоке **«Запрос, неисправности, помощь, информация»** нажмите **«Создать»** 📝  

<img src="./images/2.png" alt="пример" width="320">

---

### 🧩 Заполнение формы запроса

В форме запроса укажите:

- **Тему запроса** — например: *Изменение госномера автомобиля* 🚘  
- **Сообщение** — напишите, какие изменения необходимо внести в личный кабинет.  
- **Приложите документ:**  
  - **Свидетельство о регистрации транспортного средства (СТС)** — копию **обеих сторон** 📄  

<img src="./images/1.png" alt="пример" width="320">

После отправки запроса:

- Информация поступит **в работу профильным специалистам** 🔧  
- В Личном кабинете вы сможете **отслеживать статус** обработки и **задавать уточняющие вопросы** 🕵️  

> ⚠️ **Важно:** все изменения в личном кабинете производятся **только по оформленному запросу** через сайт или техподдержку.  

После внесения измененных данных информация отобразится в Вашем личнном кабинете. Для просмотра ее необходимо нажать на раздел "Главная" в боковом меню слева.
Откроется Ваша страница "Личный кабинет"

<img src="./images/lk.png" alt="пример">

---
<a id="room-tabs"></a>
## 💡 Советы

- Перед подачей запроса убедитесь, что все данные и документы корректны и читаемы.  
- Не отправляйте фото с бликами или размытым текстом — это замедлит обработку.  
- Проверяйте актуальность указанных данных после обновления.  

---

## 📞 Контакты службы поддержки

📅 **График работы:** ежедневно с 08:00 до 20:00  
☎️ **Горячая линия:** 8 (495) 797-96-83  
✉️ **Электронная почта:** [support@egdsk.ru](mailto:support@egdsk.ru)  
🌐 **Сайт:** [https://egdsk.ru](https://egdsk.ru/)

---

> 🧠 *Все изменения в личном кабинете ЕГДС обрабатываются вручную специалистами.  
> Чем точнее вы заполните запрос и прикрепите документы, тем быстрее он будет выполнен.*

<a href="javascript:history.back()" class="btn-back-outline">← Назад</a> [⬆ Наверх](#top)