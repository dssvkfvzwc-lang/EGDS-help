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
              </p>
        </div>
# 💳 Оплата и тарифы ЕГДС

Добро пожаловать в раздел помощи по оплате и тарифам.  
Здесь вы узнаете:

- как оплатить услуги ЕГДС;
- где посмотреть доступные тарифы по адресу;
- как проверить баланс и тарифный план в личном кабинете.

---

## 💸 Как оплачивать услуги

Вы можете оплатить услуги **тремя способами**:

1. 📱 через мобильное приложение **ЕГДС**  
2. 💻 через сайт [https://egdsk.ru](https://egdsk.ru/)  
3. 🏦 через оператора в банке  

---

### 📱 1. Через мобильное приложение «ЕГДС»

1. Скачайте и установите приложение **«ЕГДС»**.  
2. Зайдите в раздел **«Финансы»** и выберите нужный **адрес**.  
3. В открывшемся окне произведите **оплату договора**.  
4. В этом же окне можно:
   - настроить **автоплатёж** 🔁  
   - ознакомиться с **Офертой**, действующей по вашему адресу 📄  

---

### 💻 2. Как оплатить через сайт ЕГДС

1. Перейдите на сайт 👉 [https://egdsk.ru](https://egdsk.ru/)  
2. Войдите в **Личный кабинет**.  
3. Перейдите в раздел **«Баланс»**.  
4. В блоке **«Текущий баланс»** нажмите **«Пополнить»**.  
5. В открывшемся окне:
   - введите **сумму оплаты** 💰  
   - укажите **email** для отправки чека ✉️  
   - при необходимости **сохраните карту** 💳 для будущих платежей  

---

### 🏦 3. Как оплатить через оператора в банке

1. Предоставьте оператору **платёжную квитанцию** с реквизитами ООО «ЕГДС».  
2. Обязательно укажите **номер вашего договора** в квитанции.  

> ⚠️ Это важно для правильного зачисления средств на ваш лицевой счёт.  

---

### 📊 Сравнение способов оплаты

| 💰 Способ оплаты | ⚡ Скорость зачисления | 💸 Комиссия |
|------------------|----------------------|-------------|
| 📱 Приложение или 💻 сайт ЕГДС | Моментально | ❌ Нет |
| 🏦 Оператор в банке | 2–3 рабочих дня | ✅ Есть (банк взимает комиссию) |

> 💡 **Рекомендация:** Для быстрой оплаты без комиссии используйте **мобильное приложение** или **сайт ЕГДС**.

---

## 💰 Где посмотреть доступные тарифы, действующие по адресу

Чтобы уточнить информацию по тарифам:

📞 **Позвоните на горячую линию ООО «ЕГДС»:**  
**8 (495) 797-96-83**

⏰ **Режим работы:** ежедневно, без выходных, с **08:00 до 20:00**.

👩‍💼 Операторы уточнят:

- какие **тарифы** действуют по вашему адресу;  
- какие **условия подключения** доступны;  
- помогут подобрать оптимальный вариант.  

---

## 📊 Как посмотреть баланс и тарифный план в Личном кабинете

Следуйте этим шагам:

1. Перейдите на сайт 👉 [https://egdsk.ru](https://egdsk.ru/)  
2. Войдите в **Личный кабинет**.  
3. Перейдите в раздел **«Баланс»** 💳  

В этом разделе вы увидите:

- 💡 **Ваш текущий тарифный план**  
- 💰 **Актуальный баланс лицевого счёта**  
- ✅ **Статус оплаты услуг**  
- 📄 Возможность **посмотреть номер договора** и **скачать выписку**  
- 💳 Возможность **посмотреть сохранённые карты** и **задать карту для автоплатежа**  

---

## ☎️ Контакты

Если у вас остались вопросы по оплате, тарифам или балансу:

📞 **Горячая линия:** 8 (495) 797-96-83  
⏰ **Время работы:** без выходных, с 08:00 до 20:00  
🌐 **Сайт:** [https://egdsk.ru](https://egdsk.ru/)  

---

> 🧠 *Совет:* проверяйте раздел **«Баланс»** и **тарифный план** регулярно — это поможет вовремя отслеживать оплату и изменения условий обслуживания.
