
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
                В этом разделе показано, как работать с журналом событий и находить нужную информацию
              </p>
	</div>

# Журнал событий

Раздел **«Журнал событий»** позволяет пользователям просматривать всю историю действий, связанных с управлением объектами, автомобилями, телефонами, пультами и шлагбаумами.

---

В журнале событий регистрируются обработанные звонки поступающие с вызывных панелей в диспетчерскую ЕГДС, и прошедшие идентификацию по данным зарегистрированным в ЛК Пользователя.
 
Для просмотра журнала событий необходимо в навигационном меню выбрать пункт меню События.

Откроется журнал зарегистрированных событий. Здесь можно ознакомиться со списком событий, а также с фотографиями событий

Для просмотра детальной информации по событию необходимо кликнуть на дату и время события.


## 📋 Основные возможности

В **Журнале событий** фиксируются:

| Тип события | Пример |
|--------------|---------|
| 🔓 Открытие шлагбаума | «Открыт шлагбаум пользователем +7 (900) 123-45-67» |
| 🚗 Проезд автомобиля | «Распознан номер А123ВС777, проезд разрешён» |
| 📱 Изменение профиля | «Добавлен новый номер телефона +7 (900) 111-22-33» |
| 🔐 Настройка доступа | «Назначен гость с временным доступом» |
| 💳 Оплата или продление | «Оплачена услуга по договору №123456» |

---

## 🔎 Как открыть журнал событий

### В Личном кабинете:
1. Войдите в систему [https://client.egdsk.ru](https://client.egdsk.ru).  
2. Перейдите в раздел **«Журнал событий»**.  
3. Используйте фильтры по:
   - дате;
   - типу события;
   - пользователю;
   - объекту (шлагбаум, помещение и т.п.).

### В мобильном приложении:
1. Откройте приложение **ЕГДС**.  
2. В нижнем меню выберите **«Журнал»**.  
3. Выберите нужный период или фильтр.  

> 💡 Все записи хранятся в журнале **не менее 90 дней** с момента события.

---

## ⚙️ Фильтры и сортировка

Вы можете отслеживать активность по нескольким параметрам:

- **Дата и время** — для анализа конкретных периодов.  
- **Пользователь** — для проверки действий жильца или гостя.  
- **Тип события** — для анализа только определённых операций (например, «открытия шлагбаума»).  

Кнопка **«Экспорт в Excel»** позволяет выгрузить журнал для отчётности.

---

## 🧾 Пример записей

| Дата и время | Действие | Пользователь | Объект |
|---------------|-----------|---------------|---------|
| 01.11.2025 08:42 | Открытие шлагбаума | +7 (999) 123-45-67 | Въезд №1 |
| 01.11.2025 08:45 | Проезд автомобиля А123ВС777 | Распознавание номера | Въезд №1 |
| 01.11.2025 09:00 | Добавлен телефон +7 (900) 777-77-77 | Пользователь | Профиль |
| 01.11.2025 09:10 | Оплачена услуга | +7 (900) 123-45-67 | ЛК |

---

## ⚠️ Примечания

- Некоторые события (например, системные обновления или внутренние проверки) могут отображаться без номера пользователя.  
- Для получения официальной выгрузки событий за период свыше 90 дней необходимо подать заявку в техподдержку.

---

## 📞 Контакты поддержки

- Телефон: **8 (495) 797-96-83**  
- E-mail: [support@egdsk.ru](mailto:support@egdsk.ru)  
- Время работы: ежедневно **08:00–20:00**

<a href="javascript:history.back()" class="btn-back-outline">← Назад</a> [⬆ Наверх](#top)