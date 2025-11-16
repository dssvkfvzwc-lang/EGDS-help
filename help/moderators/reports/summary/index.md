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
                Раздел содержит пошаговую инструкцию по созданию финансовых отчётов
              </p>
        </div>

# Сводный отчет

Эта инструкция поможет **модераторам** сформировать **общий финансовый отчёт** по всем домам, пользователям и платежам в системе **ЕГДС**.

---

## Как сформировать общий финансовый отчёт
Для просмотра сводного отчета необходимо в навигационном меню выбрать пункт «Статистика» -> «Сводный отчет»

<img src="./images/1.png" alt="пример" width="160">

На эране отобразится страница "Сводный отчет"

![Нажмите «Изменения](./images/2.png) 

В нем отображаются поля выбора «Дата с» и «По», кнопка «Поиск»
А так же таблица, включающая поля по каждому автомобилю:

- Госномер
- Разрешен
- Запрещен
- Незарегистрирован
- Распознаный
- Проездов
- Последний раз

Отчет составляется в разрезе разделов финансового сбора денежных средств
для обеспечения бесперебойной работы барьеров и предоставления услуг
диспетчеризации.
## Сводный финансовый отчет
Сводный финансовый отчет включает в себя шесть ключевых разделов:
###1. Установка оборудования.
• Фактическая стоимость проекта на основании Договора Монтажа и
Дополнительного соглашение (если таковой имеется).

• Фактически собранные средства на установку оборудования и оплаты
выполненных работ (Установочные платежи).

• Бонусы, начисленные на установку.
### 2. Обслуживание.
• Фактическая стоимость обслуживания по договору, которая складывается из ежемесячных платежей всех участников согласно тарификации

• Фактически собранная стоимость обслуживания объекта, которая состоит из ежемесячных платежей всех участников.

• Бонусы, начисленные за обслуживание.

### 3. Прочие поступления.
• Субсидия на иные цели.
### 4. Модернизация и восстановление
• Процесс обновления объекта, приведение его в соответствие с новыми
требованиями и нормами, техническими условиями.
### 5. Стоимость депозита.
• Депозит: авансовая сумма, которую клиент вносит на счет компании
единовременно, или сумма, распределяемая пропорционально ежемесячным платежам всех участников.

> Примечание: депозит может отсутствовать в сводных финансовых отчетах объектов, находящихся на техническом обслуживании барьеров по техническому обслуживанию «все включено»

### 6. Всего бонусов к начислению.
• Бонус - фактическая сумма, которая сформировалась с переплат подключения
к управлению барьером новых жителей. Данные бонусы используются для
ежемесячной абонентской платы. В случае возникновения переплаты из
ежемесячных платежей участников, оплаченных бонусами, она не
учитывается.


Пример сводного отчета представлен ниже:

![Нажмите «Изменения](./images/3.png) 
---

## 🧩 Советы модераторам

- Перед выгрузкой отчёта убедитесь, что **все оплаты синхронизированы** (банковские данные обновлены).  
- Проверяйте корректность дат — ошибки в периоде часто искажают отчёт.  
- Если отчёт содержит нулевые суммы, проверьте, подключён ли выбранный дом к финансовому модулю.  
- Для регулярных отчётов можно настроить **автоматическую выгрузку** (через меню «Шаблоны отчётов»).

---

## ⚠️ Возможные ошибки

| Сообщение | Причина | Решение |
|------------|----------|----------|
| «Нет данных за выбранный период» | Не выбраны объекты или период без операций | Измените параметры и повторите запрос |
| «Ошибка генерации отчёта» | Временный сбой сервера | Попробуйте повторно через 5 минут |
| «Недостаточно прав» | Модератор без прав на финансы | Обратитесь к администратору дома |

---

## 📞 Поддержка

Если отчёт не формируется или содержит ошибки:  
- Телефон: **8 (495) 797-96-83**  
- Почта: [support@egdsk.ru](mailto:support@egdsk.ru)  
- Время работы: **ежедневно с 08:00 до 20:00**

<a href="javascript:history.back()" class="btn-back-outline">← Назад</a> [⬆ Наверх](#top)