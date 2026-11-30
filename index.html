<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>13주차 실습 — 이벤트 처리 기초와 응용</title>
  <style>
    body {
      font-family: system-ui, -apple-system, sans-serif;
      max-width: 640px;
      margin: 40px auto;
      padding: 0 16px;
      line-height: 1.5;
    }
    section {
      border: 1px solid #ddd;
      border-radius: 8px;
      padding: 16px;
      margin-bottom: 20px;
    }
    h2 {
      margin-top: 0;
      font-size: 1.1rem;
    }
    .count-value {
      font-size: 2rem;
      font-weight: bold;
      margin: 8px 0 12px;
    }
    button {
      padding: 6px 12px;
      margin-right: 6px;
      cursor: pointer;
    }
    .tab-btn.active {
      background-color: #2563eb;
      color: #fff;
      border: 1px solid #2563eb;
      border-radius: 4px;
    }
    .tab-panel {
      margin-top: 12px;
      padding: 12px;
      background: #f8fafc;
      border-radius: 6px;
    }
  </style>
</head>
<body>
  <!-- ① 기본: 카운터 -->
  <section>
    <h2>① 카운터</h2>
    <div id="countDisplay" class="count-value">0</div>
    <button id="incBtn" type="button">+1</button>
    <button id="decBtn" type="button">-1</button>
    <button id="resetBtn" type="button">초기화</button>
  </section>

  <!-- ② 응용: 목록 추가 -->
  <section>
    <h2>② 목록 추가</h2>
    <form id="todoForm">
      <input id="todoInput" type="text" placeholder="할 일이나 메모를 입력하세요" />
      <button id="addBtn" type="submit">추가</button>
    </form>
    <ul id="todoList"></ul>
  </section>

  <!-- ③ 심화: 탭 전환 -->
  <section>
    <h2>③ 탭 전환</h2>
    <div id="tabButtons">
      <button type="button" class="tab-btn" data-tab="tab1">탭 1</button>
      <button type="button" class="tab-btn" data-tab="tab2">탭 2</button>
      <button type="button" class="tab-btn" data-tab="tab3">탭 3</button>
    </div>
    <div id="tab1" class="tab-panel">첫 번째 탭 내용입니다.</div>
    <div id="tab2" class="tab-panel" hidden>두 번째 탭 내용입니다.</div>
    <div id="tab3" class="tab-panel" hidden>세 번째 탭 내용입니다.</div>
  </section>

  <script>
    // 상태(State)
    let count = 0;
    const items = [];
    let activeTab = "tab1";

    // DOM 요소
    const countDisplay = document.getElementById("countDisplay");
    const incBtn = document.getElementById("incBtn");
    const decBtn = document.getElementById("decBtn");
    const resetBtn = document.getElementById("resetBtn");

    const todoForm = document.getElementById("todoForm");
    const todoInput = document.getElementById("todoInput");
    const todoList = document.getElementById("todoList");

    const tabButtons = document.querySelectorAll(".tab-btn");
    const tabPanels = document.querySelectorAll(".tab-panel");

    // ① 화면 렌더링은 render() 한 곳에서 처리
    function render() {
      countDisplay.textContent = count;

      todoList.innerHTML = "";
      for (const text of items) {
        const li = document.createElement("li");
        li.textContent = text;
        todoList.appendChild(li);
      }

      tabButtons.forEach((btn) => {
        btn.classList.toggle("active", btn.dataset.tab === activeTab);
      });

      tabPanels.forEach((panel) => {
        panel.hidden = panel.id !== activeTab;
      });
    }

    // ① 카운터 이벤트
    incBtn.addEventListener("click", () => {
      count += 1;
      render();
    });

    decBtn.addEventListener("click", () => {
      count -= 1;
      render();
    });

    resetBtn.addEventListener("click", () => {
      count = 0;
      render();
    });

    // ② 목록 추가 이벤트 (Enter 키 제출도 함께 지원)
    todoForm.addEventListener("submit", (e) => {
      e.preventDefault();
      const trimmed = todoInput.value.trim();
      if (!trimmed) return;

      items.push(trimmed);
      todoInput.value = "";
      todoInput.focus();
      render();
    });

    // ③ 탭 전환 이벤트
    tabButtons.forEach((btn) => {
      btn.addEventListener("click", () => {
        activeTab = btn.dataset.tab;
        render();
      });
    });

    // 초기 렌더링
    render();
  </script>
</body>
</html>
