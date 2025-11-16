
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
	
# Оглавление
- [Что делает мобильное приложение «ЕГДС»](#section-description)
- [Установка приложения](#building-list)
- [Вход в приложение](#building-list2)
- [Видеокурс (обучение)](#building-list1)
- [Редкатирование профиля](#room-edit)
- [Оплата услуг](#room-buttons)
- [Управление шлагбаумом](#room-tabs)
- [Поддержка](#room-tabs12)
- [Настройки](#room-tabs1)
- [Настройка уведомлений](#room-tabs2)
- [Решение проблем](#room-tabs3)

<a id="section-description"></a>

# 📲 Что делает мобильное приложение «ЕГДС»

Мобильное приложение **«ЕГДС»** позволяет:

- 🚗 Управлять шлагбаумом дистанционно;  
- 🧾 Оплачивать услуги и просматривать баланс;  
- 📨 Создавать и отслеживать заявки;  
- 🧍‍♂️ Редактировать личный профиль и автомобили;  
- 🔔 Получать уведомления о событиях и оплатах.  

Доступно для платформ **Android** и **iOS**.

---
<a id="building-list"></a>
## 🔧 Установка приложения

### 📱 Для Android
1. Откройте **Google Play**.  
2. Введите в поиске `ЕГДС`.  
3. Нажмите **Установить**.  
4. Или перейдите по ссылке:  
   👉 [Скачать с Google Play](https://play.google.com/store/apps/details?id=ru.egds.EgdsMobile)
   
<img src="./images/15.png" alt="" width="200">

### 🍏 Для iOS
1. Откройте **App Store**.  
2. Введите в поиске `ЕГДС`.  
3. Нажмите **Загрузить**.  
4. Или перейдите по ссылке:  
   👉 [Скачать с App Store](https://apps.apple.com/ru/app/егдс/id1433906133)
   
<img src="./images/16.png" alt="" width="200">

---
<a id="building-list2"></a>
## 🔐 Вход в приложение

1. Введите **номер телефона** в поле авторизации.  
2. Нажмите **«Получить код»**.  
3. На ваш телефон поступит **входящий звонок** — отвечать не нужно.  
4. Введите **последние 4 цифры** номера, с которого поступил звонок — это и есть ваш код доступа.  
5. Нажмите **«Подтвердить»** ✅  

> 💡 При каждом новом входе код генерируется заново — это безопасно и просто.

<a id="building-list1"></a>
## 🎓 Видеокурс (обучение)

При первом запуске приложение предлагает:

- Смотреть
- Позже

> Курс можно позже открыть через Ещё → раздел "Справка".

<img src="./images/1.png" alt="" width="200">

<a id="room-edit"></a>
## 🧍‍♂️Редкатирование профиля

- Регистрация
- Настройки
- Настройки уведомлений

<img src="./images/11.png" alt="" width="200">

<a id="room-buttons"></a>
## 💳 Оплата услуг
- В разделе **«Финансы»** можно оплатить услуги онлайн.  
- Настройте **автоплатёж** и не беспокойтесь о просрочках.  
- Все транзакции защищены и проходят моментально. 
 
<img src="./images/8.png" alt="" width="200">

<a id="room-tabs"></a>
## 🚧 Управление шлагбаумом
- Открывайте барьер в один клик прямо с телефона.  
- Просматривайте **видеопоток с камер** и историю открытий.  
- Если подключена система распознавания номеров — проезд будет открываться автоматически. 
- Ознакомление с управлением в разделе "Жесты управления барьером"

<img src="./images/9.png" alt="" width="200">

<a id="room-tabs12"></a>
## 🔧 Поддержка
В разделе отображаются:

- Уведомления
- Техподдержка
- Справка
- Жесты управления барьером
- О программе

<img src="./images/2.png" alt="" width="200"> 

<a id="room-tabs1"></a>
## ⚙️ Настройки
Настройте приложение "под себя":

<img src="./images/10.png" alt="" width="200"> 

<a id="room-tabs2"></a>
## 🔔 Настройка уведомлений
Включайте уведомления по Вашем запросам в лююом удоном виде:
- Email
- WatsApp
- Push

<img src="./images/12.png" alt="" width="200"> 


---
<a id="room-tabs3"></a>
## 🛠 Решение проблем

**Если приложение не открывается:**
1. Удалите и установите его заново.  
2. Проверьте стабильность интернет-соединения.  
3. Убедитесь, что VPN отключён.  

**Если не приходит код:**
- Проверьте, что номер телефона введён правильно.  
- Убедитесь, что телефон принимает входящие звонки.  

Если проблема сохраняется — обратитесь в техподдержку.

---

## 📞 Контакты службы поддержки

📅 **График работы:** ежедневно, с 08:00 до 20:00  
☎️ **Горячая линия:** 8 (495) 797-96-83  
✉️ **Электронная почта:** [support@egdsk.ru](mailto:support@egdsk.ru)  
🌐 **Сайт:** [https://egdsk.ru](https://egdsk.ru/)

---

> 💡 *Мобильное приложение «ЕГДС» — это ваш персональный инструмент для управления шлагбаумом, заявками и оплатой, где бы вы ни находились.*

<a href="javascript:history.back()" class="btn-back-outline">← Назад</a> [⬆ Наверх](#top)