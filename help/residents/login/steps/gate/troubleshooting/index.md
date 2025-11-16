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
                Здесь приведены возможные причины неисправности, способы проверки доступа и инструкции по обращению в поддержку
              </p>
	</div>

# Что делать, если шлагбаум не открывается

Если шлагбаум не реагирует на команды с телефона, брелока или мобильного приложения — выполните следующие шаги.

---

## 1. Проверьте соединение

- Убедитесь, что **есть интернет-соединение** (Wi-Fi или мобильные данные).  
- Если вы используете **мобильное приложение ЕГДС**, попробуйте обновить страницу или перезапустить приложение.  
- При необходимости — **переустановите приложение** (удалите, перезагрузите телефон и установите заново).

---

## 2. Проверьте права доступа

- Войдите в **Личный кабинет** → раздел **«Помещения» / «Барьеры»**.  
- Убедитесь, что ваш **номер телефона** и **автомобиль** зарегистрированы в системе.  
- Если лимит на количество автомобилей или номеров телефонов превышен — система может отклонить команду на открытие.  
- При необходимости обратитесь к **модератору** (председателю ТСЖ / управляющей компании) для уточнения доступа.

---

## 3. Проверьте устройство управления

### 📱 Если открываете с телефона:
- Проверьте, что **номер зарегистрирован** в Личном кабинете.  
- Звонок на номер шлагбаума должен идти **с зарегистрированного телефона**.  
- Если звонок не проходит — попробуйте **с другого оператора связи** или проверьте баланс.

### 🔘 Если используете брелок или метку:
- Проверьте, что батарейка не разряжена.  
- Попробуйте поднести брелок ближе к считывателю.  
- Если брелок утерян или повреждён — закажите новый через **Личный кабинет → Заказы → Брелоки и метки**.

---

## 4. Проверка оборудования

- Осмотрите шлагбаум: если мигает индикатор ошибки, зафиксируйте это (фото или видео).  
- Не пытайтесь открывать или поднимать шлагбаум вручную.  
- В случае повреждения оборудования сообщите об этом в диспетчерскую.

---

## 5. Сообщите о проблеме диспетчеру

Свяжитесь с оператором диспетчерской службы:

- ☎ **8 (495) 797-96-83**  
  ⏰ Без выходных: **08:00–20:00**

Сообщите:
- Адрес объекта и номер помещения.  
- Как вы пытались открыть шлагбаум (телефон, брелок, приложение).  
- Время, когда произошла ошибка.  
- (По возможности) приложите фото или видео.

---

## 6. Возможные причины неисправности

| Причина | Решение |
|----------|----------|
| Превышен лимит проездов | Уточните лимиты в разделе **«Главная → Лимиты»** |
| Нет связи с сервером | Попробуйте позже или через другое соединение |
| Повреждён брелок или считыватель | Сообщите в техподдержку |
| Ошибка приложения | Обновите или переустановите ЕГДС |
| Неисправность барьера | Обратитесь к диспетчеру, не пытайтесь открывать вручную |

---

## 7. Дополнительные рекомендации

- Проверяйте актуальность **версии мобильного приложения ЕГДС**.  
- Если используете **iOS** или **Android**, убедитесь, что разрешены уведомления и доступ в интернет.  
- Для постоянных проблем с открытием — подайте заявку в **разделе «Техподдержка»** Личного кабинета.

---

## Контакты поддержки

- 📞 Горячая линия: **8 (495) 797-96-83**  
- ✉ Email: [support@egdsk.ru](mailto:support@egdsk.ru)  
- 🌐 Сайт: [https://egdsk.ru](https://egdsk.ru/)  