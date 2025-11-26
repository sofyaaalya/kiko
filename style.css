:root {
  --primary-emerald: #1C4538;
  --primary-emerald-hover: #15332B;
  --light-bg: #e5f7eb;
  --text: #333;
  --white: #fff;
  --shadow: 0 4px 15px rgba(0,0,0,0.08);
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Geometria', Arial, sans-serif;
  line-height: 1.7;
  color: var(--text);
  background-color: var(--light-bg);
  scroll-behavior: smooth;
  position: relative;
}

.container {
  width: 90%;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

/* === Шрифты === */
.kindentosca {
  font-family: 'Kindentosca', cursive;
}

/* === Кнопки (все мерцают) === */
.btn {
  display: inline-block;
  padding: 14px 36px;
  background: var(--primary-emerald);
  color: var(--white);
  text-decoration: none;
  border-radius: 50px;
  font-weight: 600;
  font-size: 1.05rem;
  transition: all 0.3s ease;
  box-shadow: 0 4px 12px rgba(28, 69, 56, 0.3);
  border: none;
  cursor: pointer;
  position: relative;
  overflow: hidden;
  z-index: 1;
}

.btn::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(45deg, var(--primary-emerald), #3A7D5F);
  border-radius: 50px;
  opacity: 0;
  transition: opacity 0.3s ease;
  z-index: -1;
}

.btn:hover {
  background: var(--primary-emerald-hover);
  transform: translateY(-2px);
  box-shadow: 0 6px 16px rgba(28, 69, 56, 0.4);
}

.btn:hover::after {
  opacity: 0.15;
}

/* Мерцание */
.btn {
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.05); opacity: 0.9; }
  100% { transform: scale(1); }
}

.btn-secondary {
  background: var(--white);
  color: var(--primary-emerald);
  box-shadow: 0 4px 12px rgba(28, 69, 56, 0.1);
}

.btn-secondary:hover {
  background: #f0f0f0;
  color: var(--primary-emerald-hover);
  box-shadow: 0 6px 16px rgba(28, 69, 56, 0.2);
}

/* === Header (чёрная) === */
header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  background: #000;
  box-shadow: var(--shadow);
  z-index: 2000;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 0;
}

.logo img {
  height: 44px;
  object-fit: contain;
}

.burger {
  display: none;
  flex-direction: column;
  cursor: pointer;
  width: 30px;
  height: 22px;
  justify-content: space-between;
}

.burger span {
  height: 3px;
  width: 100%;
  background: var(--white);
  border-radius: 2px;
  transition: 0.3s;
}

nav ul {
  display: flex;
  list-style: none;
  gap: 24px;
}

nav a {
  text-decoration: none;
  color: var(--white);
  font-weight: 500;
  font-size: 1rem;
  transition: color 0.25s;
}

nav a:hover {
  color: var(--primary-emerald);
}

.whatsapp-btn {
  margin-left: 20px;
  color: #25d366;
  font-size: 1.4rem;
  text-decoration: none;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.1); opacity: 0.9; }
  100% { transform: scale(1); }
}

/* === Параллакс-баннер === */
.hero {
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--white);
  text-align: center;
  position: relative;
  overflow: hidden;
  padding-top: 80px;
}

.parallax-layer {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 120%;
  background: url('images/hero-bg.jpg') center/cover no-repeat;
  will-change: transform;
  z-index: 1;
}

.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.45);
}

.hero-content {
  position: relative;
  z-index: 3;
  max-width: 800px;
  padding: 0 20px;
  text-shadow: 0 2px 8px rgba(0,0,0,0.3);
}

.hero h1 {
  font-size: 2.4rem;
  margin: 0;
  font-weight: 300;
  text-transform: uppercase;
  line-height: 1.2;
  font-family: 'Kindentosca', cursive;
  color: var(--primary-emerald);
}

.hero-buttons {
  display: flex;
  gap: 20px;
  justify-content: center;
  margin-top: 30px;
}

/* === Sections === */
.section {
  padding: 90px 0;
  position: relative;
}

.section-title {
  font-size: 2rem;
  color: var(--primary-emerald);
  text-transform: uppercase;
  font-weight: 300;
  margin-bottom: 45px;
  text-align: center;
  position: relative;
  font-family: 'Kindentosca', cursive;
}

.section-title::after {
  content: '';
  display: block;
  width: 60px;
  height: 3px;
  background: var(--primary-emerald);
  margin: 12px auto 0;
  opacity: 0;
  transform: scaleX(0);
  transform-origin: left;
  transition: all 0.6s ease;
}

.fade-in.appear .section-title::after {
  opacity: 1;
  transform: scaleX(1);
}

.text-center {
  text-align: center;
  margin-bottom: 20px;
}

/* === Почему наращивание волос? === */
#why-hair-extension .section-title {
  text-align: center;
  font-size: 2.2rem;
  line-height: 1.3;
}

.benefits-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 25px;
  margin-top: 40px;
}

.benefit-card {
  background: #fff;
  padding: 25px;
  border-radius: 16px;
  box-shadow: var(--shadow);
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  border-top: 2px solid var(--primary-emerald);
}

.benefit-card:hover {
  transform: translateY(-6px) rotate(0.5deg);
  box-shadow: 0 10px 25px rgba(28, 69, 56, 0.25);
  border-top-color: var(--primary-emerald);
}

.benefit-card h3 {
  color: var(--primary-emerald);
  font-weight: 600;
  margin-bottom: 10px;
  font-size: 1.2rem;
  font-family: 'Kindentosca', cursive;
}

.benefit-card p {
  font-size: 0.95rem;
  color: #555;
  line-height: 1.5;
}

/* === Почему мы? (старая) === */
.center-bg {
  background: url('images/salon-bg.jpg') center/cover no-repeat;
  padding: 60px 20px;
  border-radius: 20px;
  position: relative;
}

.center-box {
  background: rgba(255,255,255,0.95);
  padding: 30px;
  border-radius: 20px;
  max-width: 600px;
  margin: 0 auto;
  box-shadow: 0 4px 20px rgba(0,0,0,0.1);
}

.center-box ul {
  list-style: none;
  padding-left: 0;
}

.center-box li {
  margin-bottom: 10px;
  font-size: 0.95rem;
  color: #333;
  opacity: 0;
  transform: translateX(-10px);
  transition: all 0.3s ease;
}

.fade-in.appear .center-box li {
  opacity: 1;
  transform: translateX(0);
}

/* === Почему именно мы? (новая) === */
.values-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 28px;
  margin-top: 40px;
  position: relative;
  z-index: 2;
}

.value-card {
  background: #fff;
  padding: 30px;
  border-radius: 20px;
  box-shadow: 0 6px 20px rgba(0,0,0,0.08);
  text-align: center;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  border: 1px solid rgba(28, 69, 56, 0.2);
  opacity: 0;
  transform: translateY(30px);
  position: relative;
  overflow: hidden;
}

.value-card::before {
  content: '';
  position: absolute;
  top: -2px;
  left: -2px;
  right: -2px;
  bottom: -2px;
  background: linear-gradient(45deg, var(--primary-emerald), #3A7D5F);
  z-index: -1;
  border-radius: 22px;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.value-card:hover::before {
  opacity: 1;
}

.value-card.animated {
  opacity: 1;
  transform: translateY(0);
}

.value-card:hover {
  transform: translateY(-10px) scale(1.02);
  box-shadow: 0 12px 30px rgba(28, 69, 56, 0.2);
}

.value-icon {
  margin-bottom: 20px;
  display: flex;
  justify-content: center;
  align-items: center;
}

.value-icon svg {
  width: 52px;
  height: 52px;
  fill: var(--primary-emerald);
  transition: all 0.3s ease;
}

.value-card:hover .value-icon svg {
  transform: scale(1.2) rotate(5deg);
  fill: #15332B;
}

.value-card h3 {
  color: var(--primary-emerald);
  font-size: 1.35rem;
  margin: 15px 0 14px;
  font-weight: 600;
  font-family: 'Kindentosca', cursive;
  transition: color 0.3s;
}

.value-card:hover h3 {
  color: var(--primary-emerald-hover);
}

.value-card p {
  font-size: 0.97rem;
  color: #555;
  line-height: 1.6;
}

/* === Обо мне === */
.about-grid {
  display: flex;
  gap: 40px;
  align-items: flex-start;
  flex-wrap: wrap;
}

.about-img {
  width: 100%;
  max-width: 500px;
  border-radius: 24px;
  box-shadow: var(--shadow);
}

.about-text {
  flex: 1;
  min-width: 300px;
}

/* === Программа по дням === */
.program-days {
  display: flex;
  flex-direction: column;
  gap: 30px;
  margin-top: 40px;
}

.day-card {
  background: #fff;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: var(--shadow);
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.day-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 10px 25px rgba(28, 69, 56, 0.2);
}

.day-header {
  background: var(--primary-emerald);
  color: white;
  padding: 15px 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: 600;
}

.day-header h3 {
  font-size: 1.4rem;
  margin: 0;
  font-family: 'Kindentosca', cursive;
}

.day-header span {
  font-size: 0.9rem;
  opacity: 0.9;
}

.day-content {
  padding: 25px;
}

.day-content h4 {
  color: var(--primary-emerald);
  margin-top: 0;
  margin-bottom: 15px;
  font-size: 1.2rem;
  font-family: 'Kindentosca', cursive;
}

.day-content ul {
  list-style: none;
  padding-left: 0;
  margin: 0;
}

.day-content li {
  margin-bottom: 8px;
  position: relative;
  padding-left: 15px;
  opacity: 0;
  transform: translateX(-10px);
  transition: all 0.3s ease;
}

.day-content li::before {
  content: "•";
  position: absolute;
  left: 0;
  color: var(--primary-emerald);
}

.fade-in.appear .day-content li {
  opacity: 1;
  transform: translateX(0);
}

/* === Тарифы === */
.tariffs {
  display: flex;
  gap: 30px;
  flex-wrap: wrap;
  justify-content: center;
  margin-top: 40px;
}

.tariff-card {
  background: #fff;
  border: 2px solid #e0e0e0;
  padding: 30px 20px;
  border-radius: 20px;
  width: 100%;
  max-width: 320px;
  text-align: center;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  box-shadow: var(--shadow);
}

.tariff-card h3 {
  color: var(--primary-emerald);
  margin: 15px 0 10px;
  font-size: 1.3rem;
  font-family: 'Kindentosca', cursive;
}

.tariff-card p {
  font-size: 0.95rem;
  color: #555;
  line-height: 1.5;
  margin-bottom: 15px;
}

.tariff-card strong {
  font-size: 1.8rem;
  color: var(--primary-emerald);
  display: block;
  margin: 15px 0;
  font-family: 'Kindentosca', cursive;
}

.tariff-card:hover {
  transform: translateY(-8px) scale(1.01);
  box-shadow: 0 12px 30px rgba(28, 69, 56, 0.3);
  border-color: var(--primary-emerald);
}

/* Мягкое мерцание для SUPER */
.tariff-card.highlight {
  border: 2px solid #15332B;
  position: relative;
  transform: scale(1.03);
  z-index: 2;
}

.tariff-card.highlight::after {
  content: '';
  position: absolute;
  top: -2px;
  left: -2px;
  right: -2px;
  bottom: -2px;
  background: linear-gradient(45deg, var(--primary-emerald), #3A7D5F);
  z-index: -1;
  border-radius: 20px;
  opacity: 0;
  animation: glowPulse 3s infinite ease-in-out;
}

@keyframes glowPulse {
  0%, 100% { opacity: 0; transform: scale(1); }
  50% { opacity: 0.3; transform: scale(1.02); }
}

/* === FAQ === */
.faq-list {
  margin-top: 30px;
}

.faq-item {
  border-bottom: 1px solid #eee;
  margin-bottom: 15px;
}

.faq-question {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 0;
  cursor: pointer;
  font-weight: 500;
  color: var(--primary-emerald);
  transition: color 0.2s;
  font-family: 'Kindentosca', cursive;
  font-size: 1.1rem;
  border-top: 1px solid #ccc;
}

.faq-question:hover {
  color: var(--primary-emerald-hover);
}

.faq-question .toggle {
  width: 40px;
  height: 40px;
  background: var(--primary-emerald);
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  color: var(--white);
  font-size: 1.5rem;
  font-weight: bold;
  transition: all 0.3s ease;
  cursor: pointer;
}

.faq-item.active .faq-question .toggle {
  background: #f0f0f0;
  color: var(--primary-emerald);
  transform: rotate(45deg);
}

.faq-answer {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.4s ease, padding 0.4s ease;
  padding: 20px 0 15px 0;
  font-size: 0.95rem;
  color: #555;
  line-height: 1.6;
  border-bottom: 1px solid #eee;
}

.faq-item.active .faq-answer {
  max-height: 300px;
  padding: 20px 0 15px 0;
}

/* === Рассрочка === */
#installment {
  background: linear-gradient(135deg, #f5f5f5 0%, #eeeeee 100%);
  position: relative;
  overflow: hidden;
}

#installment::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: 
    radial-gradient(circle at 10% 20%, rgba(28, 69, 56, 0.03) 0%, transparent 20%),
    radial-gradient(circle at 90% 80%, rgba(28, 69, 56, 0.04) 0%, transparent 25%),
    radial-gradient(circle at 50% 50%, rgba(28, 69, 56, 0.02) 0%, transparent 30%);
  pointer-events: none;
  z-index: 0;
}

.installment-form {
  max-width: 520px;
  margin: 0 auto;
}

.installment-form .form-group {
  margin-bottom: 20px;
}

.installment-form input {
  width: 100%;
  padding: 14px;
  border: 1px solid #ddd;
  border-radius: 12px;
  font-size: 1rem;
  font-family: inherit;
  text-align: center;
  font-weight: 600;
  letter-spacing: 2px;
}

.installment-form input:focus {
  outline: none;
  border-color: var(--primary-emerald);
  box-shadow: 0 0 0 3px rgba(28, 69, 56, 0.2);
  transition: all 0.3s ease;
}

.installment-form label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.9rem;
  color: #555;
}

.installment-form label input[type="checkbox"] {
  width: 16px;
  height: 16px;
  accent-color: var(--primary-emerald);
}

/* === Отзывы === */
.testimonials-slider {
  position: relative;
  max-width: 800px;
  margin: 0 auto;
  overflow: hidden;
}

.slider-container {
  display: flex;
  transition: transform 0.5s ease;
  gap: 20px;
}

.testimonial-item {
  flex: 0 0 100%;
  background: #fff;
  border-radius: 20px;
  box-shadow: 0 6px 20px rgba(0,0,0,0.08);
  padding: 30px;
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.testimonial-item img {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  object-fit: cover;
  margin-bottom: 20px;
  border: 3px solid var(--primary-emerald);
}

.testimonial-content {
  text-align: center;
}

.testimonial-content p {
  font-size: 1rem;
  color: #555;
  line-height: 1.6;
  margin: 20px 0;
  font-style: italic;
}

.testimonial-content h4 {
  color: var(--primary-emerald);
  font-size: 1.1rem;
  font-weight: 600;
  margin: 0;
}

.slider-controls {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-top: 30px;
}

.arrow {
  background: var(--primary-emerald);
  color: var(--white);
  border: none;
  border-radius: 50%;
  width: 50px;
  height: 50px;
  font-size: 1.5rem;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
}

.arrow:hover {
  background: var(--primary-emerald-hover);
  transform: scale(1.1);
}

/* === Форма === */
.form-bg {
  background: var(--light-bg);
}

#whatsappForm {
  max-width: 520px;
  margin: 0 auto;
}

.form-group {
  margin-bottom: 20px;
}

#whatsappForm input,
#whatsappForm select,
.modal-content input,
.modal-content select {
  width: 100%;
  padding: 14px;
  border: 1px solid #ddd;
  border-radius: 12px;
  font-size: 1rem;
  font-family: inherit;
}

#whatsappForm input:focus,
#whatsappForm select:focus,
.modal-content input:focus,
.modal-content select:focus {
  outline: none;
  border-color: var(--primary-emerald);
  box-shadow: 0 0 0 3px rgba(28, 69, 56, 0.2);
  transition: all 0.3s ease;
}

.video-container {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.6s ease, transform 0.6s ease;
  max-width: 800px;
  margin: 0 auto 30px;
}

.fade-in.appear .video-container {
  opacity: 1;
  transform: translateY(0);
}

/* === Контакты === */
.contacts-buttons {
  display: flex;
  flex-direction: column;
  gap: 20px;
  margin-top: 30px;
}

.contact-btn {
  display: block;
  background: var(--primary-emerald);
  color: var(--white);
  text-align: center;
  padding: 20px;
  border-radius: 20px;
  text-decoration: none;
  font-weight: 600;
  font-size: 1.1rem;
  box-shadow: 0 4px 12px rgba(28, 69, 56, 0.3);
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  z-index: 1;
}

.contact-btn::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(45deg, var(--primary-emerald), #3A7D5F);
  border-radius: 20px;
  opacity: 0;
  transition: opacity 0.3s ease;
  z-index: -1;
}

.contact-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 16px rgba(28, 69, 56, 0.4);
}

.contact-btn:hover::after {
  opacity: 0.15;
}

.contact-btn span {
  font-family: 'Kindentosca', cursive;
  font-size: 1.3rem;
}

.contact-btn small {
  font-size: 0.8rem;
  opacity: 0.8;
  display: block;
  margin-top: 5px;
  font-weight: normal;
}

/* === Модальное окно === */
.modal {
  display: none;
  position: fixed;
  z-index: 3000;
  left: 0;
  top: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0,0,0,0.6);
  justify-content: center;
  align-items: center;
}

.modal-content {
  background: white;
  padding: 40px;
  border-radius: 20px;
  width: 100%;
  max-width: 500px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);
  position: relative;
  animation: fadeInUp 0.4s ease;
}

@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}

.close {
  position: absolute;
  top: 20px;
  right: 20px;
  font-size: 2rem;
  cursor: pointer;
  color: #888;
}

.close:hover {
  color: #333;
}

.modal-content h2 {
  font-size: 1.8rem;
  color: var(--primary-emerald);
  text-align: center;
  margin-bottom: 10px;
  font-family: 'Kindentosca', cursive;
}

.modal-content p {
  text-align: center;
  margin-bottom: 30px;
  color: #666;
}

.modal-content label {
  display: block;
  margin-bottom: 8px;
  font-weight: 500;
  color: #333;
}

.modal-content button.btn {
  width: 100%;
  padding: 14px;
  font-size: 1.1rem;
}

/* === Анимации при прокрутке === */
.fade-in {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}

.fade-in.appear {
  opacity: 1;
  transform: translateY(0);
}

/* === Адаптивность === */
@media (max-width: 768px) {
  .burger {
    display: flex;
  }

  nav ul {
    position: fixed;
    top: 80px;
    left: 0;
    width: 100%;
    background: #000;
    flex-direction: column;
    align-items: center;
    padding: 20px 0;
    box-shadow: 0 10px 20px rgba(0,0,0,0.1);
    gap: 20px;
    clip-path: polygon(0 0, 100% 0, 100% 0, 0 0);
    transition: clip-path 0.4s ease;
  }

  nav ul.active {
    clip-path: polygon(0 0, 100% 0, 100% 100%, 0 100%);
  }

  .whatsapp-btn {
    display: none;
  }

  .hero h1 {
    font-size: 1.8rem;
  }

  .section {
    padding: 60px 0;
  }

  .section-title {
    font-size: 1.7rem;
  }

  .btn {
    padding: 12px 28px;
    font-size: 1rem;
  }

  .about-grid {
    flex-direction: column;
    text-align: center;
  }

  .center-bg {
    padding: 30px 15px;
  }

  .center-box {
    padding: 20px;
  }

  .installment-form input {
    font-size: 1.1rem;
  }

  .faq-question {
    font-size: 1rem;
  }

  .contact-btn {
    font-size: 1rem;
  }

  .testimonials-slider {
    padding: 0 20px;
  }

  .testimonial-item {
    padding: 20px;
  }

  .slider-controls {
    gap: 10px;
  }

  .arrow {
    width: 40px;
    height: 40px;
    font-size: 1.2rem;
  }
}