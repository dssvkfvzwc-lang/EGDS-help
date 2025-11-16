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
                В этом разделе вы узнаете, как войти в Личный кабинет модератора ЕГДС
              </p>
        </div>

# Как войти в ЛК модератора

Личный кабинет модератора — это инструмент для управления пользователями, объектами, оплатами и заявками в системе **ЕГДС**.  
Следуя этой инструкции, вы сможете быстро авторизоваться и приступить к работе.

---

# 🔑 Как войти в личный кабинет

Личный кабинет ЕГДС — это ваш доступ к оплате, тарифам, управлению доступом во двор и обращению в поддержку.  
Чтобы войти, выполните простые шаги.

---

## 🖥 Шаг 1. Откройте сайт

1. Перейдите на [https://egdsk.ru/](https://egdsk.ru/).
2. В правом верхнем углу нажмите кнопку **«Вход для клиентов»**.

![Нажмите «Вход для клиентов»](./imgages/1.png)

*Главная страница egdsk.ru. Кнопка входа выделена красным.*

---

## 🔒 Шаг 2. Выберите способ входа

На странице авторизации доступны два варианта входа:

### Вариант А. По телефону и паролю

1. Введите номер телефона или email, указанный при регистрации.  
2. Введите пароль.  
3. Нажмите **«Войти»**.

![Введите телефон и пароль, затем нажмите «Войти»](./img/step2-password.png)
*Форма входа по паролю.*

---

### Вариант Б. По одноразовому коду

1. Нажмите **«Войти или зарегистрироваться по коду на телефон»**.  
2. Введите номер телефона и нажмите **«Получить»**.  
3. Дождитесь звонка (отвечать не нужно).  
4. Введите последние **4 цифры** номера, с которого пришёл звонок.  
5. Нажмите **«Подтвердить»**.

![Введите последние 4 цифры номера звонка](./img/step3-code.png)
*Вход по одноразовому коду.*

---

## ✅ Шаг 3. Готово

После входа вы увидите главную страницу личного кабинета:  
- ваше имя / профиль,  
- статус доступа,  
- разделы: **Оплата**, **Доступ**, **Заявки**, **Поддержка** и другие.


*После входа вы попадаете в свой профиль.*

---

## 🧾 Шаг 4. Первый вход и смена пароля

При первом входе:

1. Система предложит сменить временный пароль.  
2. Введите новый пароль дважды.  
3. Сохраните изменения.  

> Рекомендуется использовать надёжный пароль длиной не менее 8 символов, с буквами и цифрами.

---

## ⚙️ Если не удаётся войти

| Проблема | Возможная причина | Решение |
|-----------|------------------|----------|
| **«Неверный логин или пароль»** | Ошибка ввода или неактуальные данные | Проверьте раскладку и повторите попытку |
| **«Пользователь не найден»** | Аккаунт ещё не активирован | Обратитесь к администратору ЕГДС |
| **«Ошибка соединения с сервером»** | Временные неполадки | Попробуйте снова через 5–10 минут |
| **Пароль забыт** | — | Нажмите **«Забыли пароль?»** и следуйте инструкциям |

---

## 🔁 Восстановление доступа

1. На странице входа нажмите **«Забыли пароль?»**  
2. Введите ваш e-mail или номер телефона.  
3. Получите ссылку для сброса пароля на почту или SMS.  
4. Перейдите по ссылке и задайте новый пароль.  

> 💡 После восстановления доступа вы сможете войти с новым паролем сразу же.

---

## 🧩 Советы модераторам
  
- Не сохраняйте пароль на общедоступных компьютерах.  
- Выходите из учётной записи по окончании работы.  
- При длительном бездействии сессия может завершаться автоматически — просто войдите повторно.  

---

## 📞 Поддержка

Если вход невозможен, а восстановить пароль не удаётся:

- Телефон: **8 (495) 797-96-83**  
- Почта: [support@egdsk.ru](mailto:support@egdsk.ru)  
- Время работы: **ежедневно с 08:00 до 20:00**

<a href="javascript:history.back()" class="btn-back-outline">← Назад</a> [⬆ Наверх](#top)