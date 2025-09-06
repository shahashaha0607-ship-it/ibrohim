let currentQuestion;
let correctAnswer;
let overlay = document.querySelector(".overlay");

// Boshlanishida 9 ta yopiq bo'lak yaratish
function createBlocks() {
  for (let i = 0; i < 9; i++) {
    let block = document.createElement("div");
    overlay.appendChild(block);
  }
}

// Random misol chiqarish
function newQuestion() {
  let a = Math.floor(Math.random() * 10) + 1;
  let b = Math.floor(Math.random() * 10) + 1;
  correctAnswer = a + b;
  currentQuestion = `${a} + ${b}`;
  document.getElementById("task").innerText = "Savol: " + currentQuestion;

  // Javob variantlari
  let buttons = document.querySelectorAll(".answers button");
  let answers = [correctAnswer, correctAnswer + 1, correctAnswer - 1];
  answers = answers.sort(() => Math.random() - 0.5); // aralashtirish

  buttons.forEach((btn, i) => {
    btn.innerText = answers[i];
  });
}

// Javobni tekshirish
function checkAnswer(button) {
  if (parseInt(button.innerText) === correctAnswer) {
    openBlock(); // ✅ faqat to‘g‘ri javobda blok ochiladi
  }
  newQuestion();
}

// Bitta blokni ochish
function openBlock() {
  let blocks = document.querySelectorAll(".overlay div");
  let closedBlocks = Array.from(blocks).filter(b => !b.classList.contains("hidden"));

  if (closedBlocks.length > 0) {
    let randomBlock = closedBlocks[Math.floor(Math.random() * closedBlocks.length)];
    randomBlock.classList.add("hidden"); // ✅ qora blok ochilib ketadi
  } else {
    alert("🎉 Ajoyib! Rasmni to‘liq ochdingiz!");
  }
}

// O'yinni boshlash
createBlocks();
newQuestion();
