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
                В этом разделе представлены частые вопросы пользователей и стандартные алгоритмы их решения
              </p>
        </div>

# 🧩 Опрос первой линии — часто задаваемые вопросы
 
Здесь собраны **частые вопросы пользователей** и краткие алгоритмы действий для оперативного решения типовых обращений.

---

## 🏠 Раздел 1. Доступ и вход в систему

### ❓ Пользователь не может войти в личный кабинет

**Проверить:**
1. Адрес входа — [https://client.egdsk.ru](https://client.egdsk.ru)  
2. Правильность логина и пароля.  
3. Активность пользователя в системе (не заблокирован ли).  

**Если пароль забыт:**
- Нажать **«Забыли пароль?»** → указать e-mail или телефон → дождаться письма со ссылкой.  
- При необходимости оператор может инициировать **сброс пароля вручную** через интерфейс модератора.

---

### ❓ При входе появляется ошибка «Пользователь не найден»

**Причины:**
- Аккаунт ещё не создан или не активирован.  
- Пользователь зарегистрирован по другому номеру телефона или адресу.

**Решение:**
1. Проверить наличие профиля в разделе **Пользователи → Поиск**.  
2. Если аккаунта нет — предложить пройти регистрацию.  
3. При повторной регистрации указать корректный номер телефона и e-mail.

---

## 💰 Раздел 2. Оплата и квитанции

### ❓ Пользователь оплатил, но платёж не отображается

**Действия:**
1. Проверить статус оплаты в **Отчётах → Оплаты жильцов**.  
2. Уточнить дату и способ платежа.  
3. Если прошло менее 24 часов — объяснить, что зачисление может задерживаться.  
4. Если прошло более 3 дней — направить запрос в бухгалтерию УК или службу поддержки платёжного шлюза.

---

### ❓ Как получить квитанцию или чек

**Ответ:**
- Электронный чек автоматически направляется на e-mail после оплаты.  
- Дубликат можно скачать в **ЛК → Заказы → Документы**.  
- При необходимости бухгалтерия может выдать копию чека по запросу.

---

## 🚗 Раздел 3. Проезд и доступ

### ❓ Не открывается шлагбаум / не работает метка

**Проверить:**
1. Активна ли метка в системе (**Доступы → Метки**).  
2. Дата окончания действия пропуска.  
3. Корректность привязанного номера автомобиля.  

**Если всё верно:**
- Рекомендовать перезагрузить устройство / переустановить приложение.  
- При повторной проблеме — зафиксировать обращение в **Журнал событий** и передать техническому специалисту.

---

### ❓ Гость не может проехать по пропуску

**Проверить:**
- Срок действия гостевого доступа.  
- Статус заявки: одобрена ли модератором / старшим по дому.  
- Наличие совпадения госномера в базе.

**Если требуется:**  
Модератор может **создать или продлить** пропуск вручную через раздел **Гостевые доступы**.

---

## 🧾 Раздел 4. Заявки и обращения

### ❓ Как создать заявку от имени жильца

1. Модератор открывает раздел **Заявки → Создать заявку**.  
2. Указывает адрес, тип проблемы, приоритет и описание.  
3. При необходимости прикрепляет фото или документ.  
4. Назначает исполнителя и сохраняет.

---

### ❓ Как отслеживать статус заявки

- Все заявки видны в разделе **Заявки → Список**.  
- Статусы:
  - 🟡 Новая  
  - 🟢 В работе  
  - 🔵 Выполнена  
  - 🔴 Отклонена  
- Изменения статусов фиксируются в **Журнале событий**.

---

## 👤 Раздел 5. Пользователи и роли

### ❓ Как назначить старшего по дому

1. Перейти в **Пользователи → Роли**.  
2. Найти нужного жильца.  
3. Выбрать роль **«Старший по дому»** → нажать **Сохранить**.  
4. Система автоматически уведомит жильца о назначении.

---

### ❓ Как изменить права пользователя

- Перейти в **Профиль пользователя → Права доступа**.  
- Выбрать нужные параметры (просмотр, редактирование, администрирование).  
- Сохранить изменения.  

> ⚠️ Только администратор может изменять права модератора или других администраторов.

---

## 🧩 Раздел 6. Приложение и уведомления

### ❓ Приложение не показывает актуальные данные

**Рекомендовать пользователю:**
1. Обновить приложение до последней версии.  
2. Проверить подключение к интернету.  
3. Выйти и заново войти в систему.  
4. При необходимости — удалить и переустановить приложение.

---

### ❓ Не приходят push-уведомления

**Проверить:**
- Разрешения уведомлений на устройстве.  
- Настройки уведомлений в **Профиле пользователя**.  
- Подключение к интернету.

Если проблема не решается — создать заявку в техническую поддержку.

---

## ⚙️ Раздел 7. Технические ошибки

| Код | Описание | Решение |
|------|-----------|----------|
| **AUTH_FAIL** | Ошибка авторизации | Проверить логин и пароль, повторить попытку |
| **ACCESS_DENIED** | Недостаточно прав | Проверить роль пользователя |
| **SERVER_TIMEOUT** | Временная ошибка сервера | Повторить через 5 минут |
| **PAYMENT_DELAY** | Платёж в обработке | Подождать до 24 часов |

---

## 📞 Поддержка операторов

Если оператор первой линии не смог решить проблему самостоятельно:  
- Создать **внутреннюю заявку категории “Техническая”**.  
- Указать краткое описание и ID пользователя.  
- Передать обращение специалисту второй линии.

Контакты службы поддержки ЕГДС:
- **Телефон:** 8 (495) 797-96-83  
- **Почта:** [support@egdsk.ru](mailto:support@egdsk.ru)  
- **Часы работы:** ежедневно с 08:00 до 20:00  