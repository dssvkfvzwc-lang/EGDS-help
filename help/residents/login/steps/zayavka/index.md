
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
                Инструкции по подключению, оплате, доступу и работе с системой ЕГДС
              </p>
	</div>
	
<a id="section-description"></a>

# 📥 Как подать заявку на подключение

В этом разделе представлена **подробная инструкция**, как подать заявку на подключение через сайт или мобильное приложение **ЕГДС**.

- [Описание раздела](#section-description)
- [Способ 1. Через сайт ООО «ЕГДС»](#method_1)
- [Способ 2. Через мобильное приложение (только iOS)](#method_2)

<a id="section-description"></a>

---
<a id="method_1"></a>
## 🖥 Способ 1. Через сайт ООО «ЕГДС»

### 🔹 Шаг 1. Перейдите на сайт

1. Откройте сайт 👉 [https://egdsk.ru/](https://egdsk.ru/)
2. В правом верхнем углу нажмите **«Вход для клиентов»**  
   *(вы перейдёте в личный кабинет)*

---

### 🔹 Шаг 2. Войдите через код на телефон, либо введите пароль

1. Выберите пункт **«Войти или зарегистрироваться по коду на телефон»**  
2. Введите **номер телефона** → нажмите **«Получить»**  
3. На телефон поступит **входящий звонок**  
   - 📞 **Не нужно отвечать!**  
4. Запомните **последние 4 цифры номера**, с которого звонили  
5. Введите их в поле **«Код»**  
6. Нажмите **«Подтвердить»**  

Откроется Ваш **личный кабинет** 🏠

---

### 🔹 Шаг 3. Откройте раздел «Заявка на подключение»

<img src="./images/1.png" alt="пример" width="320">

Для создания запроса нажмите на кнопку **"Создать"**

---

### 🧩 Заполнение формы заявки

<img src="./images/2.png" alt="">
<img src="./images/3.png" alt="">

В открывшемся окне формы запроса укажите:

- **Здание** — выберите из выпадающего списка.
- **Тарифы** - Ознакомьтесь с инфорамцией по тарифам
- **Помещение** — выберите из выпадающего списка.
- **Кем Вы являетесь** — выберите из выпадающего списка:
 - Собственник помещения  
 - Прописаны по адресу  
- **📃 Ваши планы** — выберите из выпадающего списка:
   - Заключить договор  
   - Использовать заявки без договора 
- Выберите "Частное лицо" или "Организация"
- **Телефон 1** — телефон, по которму Вы зарегистрированны в системе добавлен автоматически.
- Для добавления дополнительного номера телефона нажмите кнопку "+" (Добавить).
- **Автомобиль 1** — введите номер автомобиля.  
- Для добавления дополнительного номера автомобиля нажмите кнопку "+" (Добавить).
- Загрузите фото Ваших документов:
   - через кнопку "Загрузить"
   - или перетащите файлы в указанное поле



<img src="./images/4.png" alt="пример">

- **Согласие** — поставьте галочку на обработку персональных данных
- Нажмите кнопку "Отправить" для отправки заявки
Либо нажмите кнопку "Отменить" для отмены отправка заявки на подключение

После отправки:

- Ваш запрос будет **передан в работу профильным специалистам** 👩‍💻  
- В Личном кабинете можно **отслеживать статус обработки** и при необходимости **задать вопросы** в чате поддержки 💬

Для этого:

- Нажмите на иконку "Профиль" в правом верхнем углу
- Выберите пункт "Уведомления"
Откроется окно "Уведомления"

<a id="building-list1"></a>
---
<a id="method_2"></a>
## 📱 Способ 2. Через мобильное приложение (только iOS)

### 🔹 Шаг 1. Установите приложение

1. Откройте **App Store**  
2. Найдите и установите приложение **ООО «ЕГДС»**  
3. Авторизуйтесь аналогично входу через сайт  

---

### 🔹 Шаг 2. Перейдите в раздел подключения

1. Запустите приложение 📱  
2. Внизу выберите вкладку **«Ещё»**  
3. Перейдите в **«Техподдержка»**  
4. Выберите пункт **«Заявка на подключение»**  

---

### 🔹 Шаг 3. Выберите адрес и тариф

1. Выберите **адрес подключения**  
2. Ознакомьтесь с **тарифами** и условиями  
3. Нажмите **«Понятно»** ✅  

---

### 🔹 Шаг 4. Заполните заявку

1. **🏠 Помещение** — номер квартиры / офиса  
2. **👤 Кем вы являетесь** — собственник / прописаны  
3. **📃 Ваши планы** — заключить договор / без договора  
4. **🏢 Кто подает заявку** — частное лицо / организация  
5. **📞 Телефон** — добавьте основной и при необходимости дополнительный  
6. **🚗 Автомобиль** — добавьте госномер  
7. **📄 Документы** — прикрепите фото  
8. **☑️ Согласие** — подтвердите обработку данных  
9. **📤 Создать заявку** — нажмите кнопку и отправьте форму  

---

## ✅ После подачи заявки

1. 🧾 **Формирование и обработка** — заявка передаётся специалистам  
2. ⏳ **Срок рассмотрения** — до **48 часов**  
3. 🔔 **Уведомление о результате** — появится:
   - в личном кабинете  
   - или в мобильном приложении  
4. 🛠 **Если возникли трудности** — обратитесь в техподдержку  

---
## ✅ Подтвердите оферту
По результатам рассмотрения Вам будет одобрена заявка, в личном кабинете пользователя в разделе "Оферта" отобразится документ "Подтверждение оферты"

Для подписания соглашения необходимо нажать в конце документа кнопку "Принимаю условия оферты":

<img src="./images/5.png" alt="">
<img src="./images/6.png" alt="">

## 📞 Контакты

📅 Ежедневно с 08:00 до 20:00  

- ☎️ **Горячая линия:** 8 (495) 797-96-83  
- ✉️ **Поддержка:** [support@egdsk.ru](mailto:support@egdsk.ru)  
- 🌐 **Сайт:** [https://egdsk.ru](https://egdsk.ru/)

---

> 💡 *Совет:* перед подачей заявки убедитесь, что у вас готовы все документы и корректно указаны данные автомобиля и телефона.

<a href="javascript:history.back()" class="btn-back-outline">← Назад</a> [⬆ Наверх](#top)
