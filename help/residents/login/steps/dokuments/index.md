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
                В этом разделе вы узнаете, какие документы необходимы для подачи заявки
              </p>
        </div>
# 📑 Какие документы нужны для подключения

Чтобы успешно подать заявку и подключиться к системе ЕГДС, необходимо **подготовить и приложить к заявке** определённые документы.  
Ниже приведён полный перечень документов для **двух типов подключения**:  
— по **договору** 🧾  
— по **заявочной системе** 📨  

---

## 🧾 Для заключения договора

Если вы планируете **заключить договор** на подключение, подготовьте следующие документы:

1. **🪪 Паспорт РФ** — разворот **2 и 3 страниц**, содержащих:
   - фотографию;
   - сведения о ФИО;
   - кем и когда выдан паспорт.

2. **🏡 Страницы паспорта с регистрацией** — раздел, где указано место жительства (постоянная прописка).

3. **📄 Свидетельство о регистрации права собственности на жильё**  
   - предоставляется **в случае отсутствия регистрации по месту жительства**.  

4. **🚗 Свидетельство о регистрации транспортного средства (СТС)**  
   - необходимо предоставить **копию обеих сторон** документа.

5. **📑 Копия договора аренды или регистрации по месту проживания**  
   - требуется **для арендаторов**, если вы проживаете по договору найма.

> ⚠️ *Все документы должны быть представлены в читаемом виде.  
Фотографии или сканы не должны содержать бликов или обрезанных частей страниц.*

---

## 📨 Для подключения по заявочной системе

Если вы подключаетесь **без заключения договора**, то необходимо приложить следующий комплект документов:

1. **🪪 Паспорт РФ** — разворот **2 и 3 страниц**, содержащих:
   - фотографию;
   - сведения о ФИО;
   - кем и когда выдан паспорт.

2. **🏡 Страницы паспорта с регистрацией** — страница с отметкой о прописке.

3. **📄 Свидетельство о регистрации права собственности на жильё**  
   - предоставляется, если **у вас нет регистрации по месту жительства**.

4. **📑 Копия договора аренды или регистрации по месту проживания**  
   - для **арендаторов** или лиц, проживающих по договору найма.

---

## 💡 Полезные советы

- Проверьте, чтобы **все документы были актуальны** и содержали читаемые данные.  
- Загружайте **качественные фотографии** — при необходимости сделайте снимки при дневном освещении.  
- Форматы файлов, которые принимаются системой:
  - JPG / PNG — для фотографий 📷  
  - PDF — для сканов 📄  

---

## 📞 Контакты для уточнения

Если у вас возникли вопросы по документам или сложности при загрузке файлов:

📅 **График работы:** ежедневно с 08:00 до 20:00  
☎️ **Телефон:** 8 (495) 797-96-83  
✉️ **Электронная почта:** [support@egdsk.ru](mailto:support@egdsk.ru)  
🌐 **Сайт:** [https://egdsk.ru](https://egdsk.ru/)

---

> 🧠 *Перед отправкой заявки убедитесь, что все документы приложены в правильном формате и соответствуют требованиям подключения.*

<a href="javascript:history.back()" class="btn-back-outline">← Назад</a> [⬆ Наверх](#top)