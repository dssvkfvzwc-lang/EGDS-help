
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
                Описаны шаги по добавлению автомобилей, выдаче гостевых пропусков, заказу устройств и устранению неполадок
              </p>
	</div>
# 🚗 Управление шлагбаумом и доступом

В этом разделе собраны инструкции по управлению доступом для жителей:  
как добавить автомобиль, выдать гостевой пропуск, заказать брелок или решить проблему со шлагбаумом.

---
## 🔹 Тип заявки - ПИН-КОД

**ПРАВИЛА ПОДАЧИ
(Заявка на проезд автотранспорта формируются в автоматическом режиме)**

1. Для подачи заявки необходимо позвонить на номер **8-495-369-22-99 **или **8-495-79-79-683** и выбрать соответствующий пункт меню;

2. Воспользоваться мобильным приложением "ЕГДС".

При подаче заявки для проезда автотранспорта на территорию Вам будет сообщен цифровой **ПИН-КОД**

- Срок жизни каждой заявки составляет 24 часа, до ее момента закрытия;
- Заявка закрывается после того ,как по ней был пропущен автотранспорт;
- После того как вы получили ПИН-КОД Вам необходимо его передать водителю.

Водитель, подъехав к шлагбауму или воротам должен:

-  вызвать диспетчера через вызывную панель, установленную у тумбы шлагбаума или ворот
-  сообщить диспетчеру ПИН-КОД заявки
- или набрать ПИН-КОД на кодонаборной панели и нажать клавишу Enter

## 🔹 Тип заявки - Госномер автомобиля
 
1. Для подачи заявки необходимо позвонить на номер **8-929-9-24-24-66**
2. Воспользоваться мобильным приложением "ЕГДС"

При подаче заявки для проезда автотранспорта на территорию Вам необходимо сообщить диспетчеру государственный номер автотранспорта, который должен проехать на территорию.

- Срок жизни каждой заявки составляет 24 часа, до ее момента закрытия; 

- Заявка закрывается после того ,как по ней был пропущен автотранспорт.
 
Водитель, подъехав к шлагбауму или воротам должен:

-  вызвать диспетчера через вызывную панель, установленную у тумбы шлагбаума или ворот;
-  сообщить диспетчеру госномер автомобиля;
-  в случае установки системы распознания госудаственных номеров автомобилей на объекте, шлагбаум откроется автоматически при подъезде к нему автотранспорта

---

## 🔹 Как выдать гостевой доступ
1. Войдите в **Личный кабинет** → раздел **«Гости»**.  
2. Нажмите **«Создать пропуск»**.  
3. Укажите ФИО гостя и дату визита.  
4. Отправьте ссылку или код гостю — он сможет воспользоваться им при въезде.

💡 При необходимости можно ограничить время действия пропуска.

---

## 🔹 Как заказать брелок или метку для проезда
1. Перейдите в раздел **«Мои устройства»** в личном кабинете.  
2. Нажмите **«Заказать брелок / метку»**.  
3. Заполните форму и подтвердите заказ.  
4. После подтверждения управляющей компании устройство можно будет получить на месте.

---

## 🔹 Почему действует ограничение на проезд
Если шлагбаум не открывается, возможные причины:
- задолженность по оплате услуг,
- нарушение правил доступа,
- технические работы или блокировка администрацией.

📞 Для уточнения причин свяжитесь с техподдержкой или ответственным лицом по дому.

---

## 🔹 Если шлагбаум не открывается
1. Проверьте, нет ли уведомлений в личном кабинете.  
2. Убедитесь, что у вас есть действующий доступ.  
3. Попробуйте обновить приложение и повторить попытку.  
4. Если не помогло — обратитесь в **службу поддержки ЕГДС**.  


---

## 🔹 Что делать, если въехал и не могу выехать
1. Не пытайтесь открыть шлагбаум вручную.  
2. Позвоните в диспетчерскую по номеру, указанному у въезда.  
3. Сообщите номер автомобиля и адрес.  
4. Диспетчер откроет шлагбаум дистанционно.  

💬 После этого проверьте в приложении или личном кабинете, не истёк ли ваш пропуск.

## 📞 Контакты службы поддержки

📅 **График работы:** ежедневно с 08:00 до 20:00  
☎️ **Горячая линия:** 8 (495) 797-96-83  
✉️ **Электронная почта:** [support@egdsk.ru](mailto:support@egdsk.ru)  
🌐 **Сайт:** [https://egdsk.ru](https://egdsk.ru/)

[⬆ Наверх](#top)