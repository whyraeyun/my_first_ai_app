<script>
  let category = '';
  let customCriteria = '';
  let people = [];
  let person = {};
  let groupCount = 2;
  let response = '';
  let loading = false;
  let error = '';

  const API_KEY = import.meta.env.VITE_GOOGLE_AI_KEY;

  const categories = {
    team_project: {
      label: '팀플',
      fields: [
        { key: 'name', label: '이름' },
        { key: 'year', label: '학년' },
        { key: 'major', label: '전공' },
        { key: 'role', label: '강점/원하는 역할' }
      ],
      prompt: '팀플은 각자의 역할과 전공을 고려해 균형 있는 팀을 만드는 것이 중요합니다.'
    },
    recreation: {
      label: '레크리에이션',
      fields: [
        { key: 'name', label: '이름' },
        { key: 'year', label: '학년' },
        { key: 'mbti', label: 'MBTI' }
      ],
      prompt: '레크리에이션 조는 학년과 MBTI의 다양성을 고려해 조화를 이루도록 편성합니다.'
    },
    study: {
      label: '스터디',
      fields: [
        { key: 'name', label: '이름' },
        { key: 'age', label: '나이' },
        { key: 'ability', label: '학습 역량 (1~10)' }
      ],
      prompt: '스터디 조는 학습 역량과 나이를 고려해 균형 있게 편성되어야 합니다.'
    },
    custom: {
      label: '기타',
      fields: [
        { key: 'name', label: '이름' },
        { key: 'custom1', label: '입력 항목 1' },
        { key: 'custom2', label: '입력 항목 2' }
      ]
    }
  };

  function resetPeople() {
    const selectedFields = categories[category]?.fields || [];
    person = {};
    people = [];
    selectedFields.forEach(field => {
      person[field.key] = '';
    });
    response = '';
    error = '';
  }

  function addPerson() {
    if (category && Object.values(person).every(v => v.trim() !== '')) {
      people = [...people, { ...person }];
      const selectedFields = categories[category]?.fields || [];
      person = {};
      selectedFields.forEach(field => {
        person[field.key] = '';
      });
    } else {
      error = '모든 항목을 입력해주세요.';
    }
  }

  async function assignGroups() {
    if (!category || people.length === 0 || groupCount < 1) {
      error = '입력값을 확인해주세요.';
      return;
    }

    loading = true;
    error = '';
    response = '';

    const basePrompt = category === 'custom' ? customCriteria : categories[category]?.prompt || '';
    const prompt = `
조 편성 목적: ${basePrompt}

다음은 ${people.length}명의 정보입니다:
${people.map((p, i) => `${i + 1}. ${Object.entries(p).map(([k, v]) => `${k}: ${v}`).join(', ')}`).join('\n')}

이 목적에 맞춰 공정하게 ${groupCount}개의 조로 나누고, 각 조의 구성 이유도 간단히 설명해주세요.
`;

    try {
      const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'x-goog-api-key': API_KEY
        },
        body: JSON.stringify({
          contents: [{ parts: [{ text: prompt }] }]
        })
      });

      const data = await res.json();
      response = data?.candidates?.[0]?.content?.parts?.[0]?.text || 'AI 응답이 없습니다.';
    } catch (err) {
      error = 'AI 요청 중 오류가 발생했어요.';
      console.error(err);
    } finally {
      loading = false;
    }
  }
</script>

<style>
  body {
    background-color: #f5f3ff;
    margin: 0;
    font-family: 'sans-serif';
  }

  main {
    max-width: 700px;
    margin: 30px auto;
    padding: 2rem;
    border-radius: 12px;
    background-color: white;
    box-shadow: 0 4px 20px rgba(0,0,0,0.05);
  }

  h1 {
    text-align: center;
    color: #5b21b6;
  }

  label {
    display: block;
    margin-top: 1rem;
    font-weight: bold;
  }

  input, select, textarea {
    width: 100%;
    margin-top: 0.3rem;
    padding: 0.5rem;
    border: 1px solid #ccc;
    border-radius: 6px;
    margin-bottom: 0.5rem;
  }

  textarea {
    resize: vertical;
    min-height: 60px;
  }

  .card {
    background-color: #fafafa;
    padding: 1rem;
    margin-top: 1rem;
    border-radius: 10px;
    border: 1px solid #ddd;
  }

  button {
    margin-top: 1rem;
    padding: 0.7rem;
    background-color: #7c3aed;
    color: white;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    width: 100%;
  }

  button:disabled {
    background-color: #bbb;
  }

  .result-group {
    background-color: #f9f9ff;
    border-left: 5px solid #7c3aed;
    border-radius: 10px;
    padding: 1rem;
    margin-bottom: 1rem;
    white-space: pre-wrap;
  }

  .error {
    color: #dc2626;
    margin-top: 1rem;
  }

  .loading {
    color: #555;
    margin-top: 1rem;
    font-style: italic;
  }
</style>

<main>
  <h1>🧠 AI 조 편성 도우미</h1>

  <label>조 편성 유형 선택</label>
  <select bind:value={category} on:change={resetPeople}>
    <option value="">-- 선택 --</option>
    {#each Object.entries(categories) as [key, cat]}
      <option value={key}>{cat.label}</option>
    {/each}
  </select>

  {#if category === 'custom'}
    <label>조 편성 기준 (직접 입력)</label>
    <textarea bind:value={customCriteria} placeholder="예: 각 조마다 고학년 1명 포함해주세요" />
  {/if}

  {#if category}
    <h2 style="margin-top:2rem;">👤 인원 정보 입력</h2>
    {#each categories[category].fields as field}
      <label>{field.label}</label>
      <input bind:value={person[field.key]} placeholder={field.label} />
    {/each}
    <button on:click={addPerson}>+ 인원 추가</button>
  {/if}

  {#if people.length > 0}
    <h2 style="margin-top:2rem;">👥 등록된 인원</h2>
    {#each people as p, i}
      <div class="card">
        <strong>{i + 1}. {p.name}</strong><br/>
        {#each Object.entries(p) as [k, v]}
          {#if k !== 'name'}<div>{k}: {v}</div>{/if}
        {/each}
      </div>
    {/each}

    <label>조 개수</label>
    <input type="number" bind:value={groupCount} min="1" max={people.length} />

    <button on:click={assignGroups} disabled={loading}>✅ AI 조 편성 요청</button>
  {/if}

  {#if loading}
    <p class="loading">AI가 팀을 열심히 구성 중이에요...</p>
  {/if}

  {#if error}
    <p class="error">{error}</p>
  {/if}

  {#if response}
    <h2 style="margin-top:2rem;">📝 조 편성 결과</h2>
    {#each response.split(/\n{2,}/) as group}
      <div class="result-group">{group.trim()}</div>
    {/each}
  {/if}
</main>