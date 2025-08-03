<script>
  let peopleCount = 0;
  let groupCount = 2;
  let people = [];
  let response = '';
  let loading = false;
  let error = '';

  const API_KEY = import.meta.env.VITE_GOOGLE_AI_KEY;
  console.log("API_KEY :", API_KEY);
  
  function generateForms() {
    people = Array.from({ length: peopleCount }, () => ({
      name: '',
      age: '',
      gender: '',
      mbti: ''
    }));
    response = '';
    error = '';
  }

  async function assignTeams() {
    if (people.some(p => !p.name || !p.age || !p.gender || !p.mbti)) {
      error = '모든 항목을 빠짐없이 입력해 주세요.';
      return;
    }

    loading = true;
    error = '';
    response = '';

    const prompt = `
다음은 ${people.length}명의 사용자입니다. 총 ${groupCount}개의 조로 공정하게 나눠주세요.

${people.map((p, i) => `${i + 1}. 이름: ${p.name}, 나이: ${p.age}, 성별: ${p.gender}, MBTI: ${p.mbti}`).join('\n')}

각 조별 인원 이름과 조 편성 이유를 간단히 설명해주세요.
`;

    try {
      const res = await fetch(`https://generativelanguage.googleapis.com/v1/models/gemini-pro:generateContent?key=${API_KEY}`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          contents: [
            {
              parts: [
                { text: prompt }
              ]
            }
          ]
        })
      });

      const data = await res.json();
      response = data?.candidates?.[0]?.content?.parts?.[0]?.text || 'AI 응답이 없습니다.';
    } catch (err) {
      error = 'AI 요청 중 오류가 발생했어요.';
      console.error('🔥 진짜 최종 호출 에러:', err);
    } finally {
      loading = false;
    }
  }
</script>
<style>
  main {
    font-family: sans-serif;
    max-width: 700px;
    margin: 50px auto;
    padding: 2rem;
    border-radius: 12px;
    background-color: #fefefe;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  }

  h1 {
    text-align: center;
    margin-bottom: 1rem;
    color: #333;
  }

  label {
    font-weight: bold;
    margin-top: 1rem;
    display: block;
  }

  input, select {
    width: 100%;
    padding: 0.5rem;
    margin-top: 0.4rem;
    border-radius: 6px;
    border: 1px solid #ccc;
  }

  .person-card {
    border: 1px solid #ddd;
    padding: 1rem;
    border-radius: 8px;
    margin-top: 1rem;
    background-color: #fafafa;
  }

  button {
    margin-top: 2rem;
    padding: 0.8rem 1.5rem;
    background-color: #007bff;
    color: white;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    width: 100%;
  }

  button:disabled {
    background-color: #aaa;
    cursor: not-allowed;
  }

  .result {
    margin-top: 2rem;
    background: #e9f5e9;
    padding: 1rem;
    border-left: 5px solid #28a745;
    border-radius: 6px;
    white-space: pre-wrap;
  }

  .error {
    margin-top: 1rem;
    color: #d9534f;
  }

  .loading {
    margin-top: 1rem;
    color: #555;
    font-style: italic;
  }
</style>

<main>
  <h1>조 편성 AI</h1>

  <label>총 인원 수</label>
  <input type="number" bind:value={peopleCount} min="1" placeholder="예: 6" />
  <button on:click={generateForms}>입력 시작</button>

  {#if people.length}
    <label style="margin-top:2rem;">총 조 개수</label>
    <input type="number" bind:value={groupCount} min="1" max={peopleCount} placeholder="예: 2" />

    {#each people as person, i}
      <div class="person-card">
        <strong>👤 인원 {i + 1}</strong>
        <label>이름</label>
        <input bind:value={person.name} placeholder="예: 이래윤" />

        <label>나이</label>
        <input type="number" bind:value={person.age} />

        <label>성별</label>
        <select bind:value={person.gender}>
          <option value="" disabled selected>선택하세요</option>
          <option>남성</option>
          <option>여성</option>
          <option>기타</option>
        </select>

        <label>MBTI</label>
        <input bind:value={person.mbti} placeholder="예: ENFP" />
      </div>
    {/each}

    <button on:click={assignTeams} disabled={loading}>AI 조 편성 요청하기</button>
  {/if}

  {#if loading}
    <p class="loading">AI가 열심히 팀을 나누고 있어요...</p>
  {/if}

  {#if error}
    <p class="error">{error}</p>
  {/if}

  {#if response}
    <div class="result">{response}</div>
  {/if}
</main>