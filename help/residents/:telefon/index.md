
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
                В этом разделе показано, как добавить, изменить или удалить телефон в личном кабинете или мобильном приложении
              </p>
	</div>

# Управление телефоном

В этом разделе описано, как добавить, изменить или удалить телефон в системе ЕГДС, чтобы иметь возможность открывать шлагбаум и получать уведомления.

---
Для управления барьером с помощью телефона информация о номере телефона должна присутствовать в личном кабинете.

#//вставить скриншоты


## 📱 Где управлять телефонами

Управление телефонами доступно:

- В **мобильном приложении «ЕГДС»** в разделе **Профиль → Телефоны**.  
- В **Личном кабинете** на сайте [https://egdsk.ru](https://egdsk.ru/) → **Мой профиль**.  

---

## ➕ Добавление телефона
 
Для добавления номера телефона необходимо в карточке помещения в области отображения телефонов нажать кнопку Добавить
 
Откроется форма добавления телефона.
 


1. Войдите в **Личный кабинет**.  
2. Перейдите в раздел **Мой профиль → Телефоны**.  
3. Нажмите **«Добавить телефон»**.  
4. Введите номер в формате `+7XXXXXXXXXX`.  
5. Укажите тип доступа:  
   - **Основной** — для владельца.  
   - **Гость** — для временного доступа (например, родственники или гости).  
6. Подтвердите добавление через **SMS** или **звонок-подтверждение**.  
7. После подтверждения номер появится в списке активных.

> ⚠️ Один пользователь может иметь до **5 активных номеров**.

---

| **Наименование поля**        | **Описание** |
|------------------------------|--------------|
| **Номер** | Номер телефона вводится в формате `7XXXXXXXXXX` (без пробелов и знаков “+”).<br>**Открытие звонком:** в случае заполнения этого поля с указанного телефонного номера звонком можно будет открыть шлагбаум. |
| **Подача заявок** | В случае заполнения этого поля с указанного телефонного номера можно подавать заявки. |
| **Мобильное приложение** | В случае заполнения этого поля с указанного телефонного номера можно будет установить мобильное приложение. |
| **Личный кабинет на сайте** | В случае заполнения этого поля с указанного телефонного номера можно будет осуществлять вход в личный кабинет (ЛК) помещений на сайте: [https://client.egdsk.ru](https://client.egdsk.ru) |
| **Только чтение в приложениях** | В случае заполнения этого поля с указанного телефонного номера будут запрещены правки в ЛК и мобильном приложении. |
| **Примечание** | Указывается, кому принадлежит данный номер телефона. |



---

> ⚠️ **Внимание!**  
> Необходимо помнить, что во вкладке **«Лимиты»** указано максимальное количество номеров телефонов, которое можно зарегистрировать в системе.

## 🗑 Удаление телефона

1. Перейдите в раздел **Телефоны**.  
2. Выберите номер, который нужно удалить.  
3. Нажмите **«Удалить»**.  
4. Подтвердите действие.  

Удалённый номер теряет доступ к управлению шлагбаумом и не получает уведомлений.

---

## 🔄 Изменение основного номера

1. В разделе **Телефоны** выберите текущий основной номер.  
2. Нажмите **«Сделать основным»** на другом номере.  
3. Новый номер автоматически станет главным для входа и уведомлений.

---

## 📞 Телефон не работает или не открывает шлагбаум

Если шлагбаум не реагирует на звонки:

1. Убедитесь, что звоните с **зарегистрированного номера**.  
2. Проверьте, не изменился ли **основной номер** в профиле.  
3. Перезагрузите телефон и попробуйте снова.  
4. Если не помогает — удалите номер и добавьте заново.  

> Если звонок не проходит — проверьте баланс или блокировку исходящих вызовов.  

---

## ⚙️ Настройка уведомлений

В мобильном приложении:
- Перейдите в **Профиль → Настройки уведомлений**.  
- Включите уведомления для операций и статусов.  
- Разрешите уведомления в настройках смартфона (iOS / Android).

---

## 🧩 Частые вопросы

**Можно ли добавить несколько телефонов?**  
Да, до 5 номеров на одного пользователя.  

**Можно ли открыть шлагбаум с телефона родственника?**  
Да, если номер добавлен как «Гость».  

**Почему номер не добавляется?**  
Проверьте формат номера и наличие связи. Возможно, превышен лимит номеров.

---

## 📞 Контакты поддержки

- Телефон: **8 (495) 797-96-83**  
- E-mail: [support@egdsk.ru](mailto:support@egdsk.ru)  
- Время работы: **ежедневно с 08:00 до 20:00**  