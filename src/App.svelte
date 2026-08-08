<script>
  let num1 = '';
  let num2 = '';
  let operador = '';
  let resultado = '';

  function calcular(op) {
    const a = parseFloat(num1);
    const b = parseFloat(num2);

    if (isNaN(a) || isNaN(b)) {
      resultado = 'Erro: entradas inválidas';
      return;
    }

    switch (op) {
      case '+':
        resultado = a + b;
        break;
      case '-':
        resultado = a - b;
        break;
      case '*':
        resultado = a * b;
        break;
      case '/':
        resultado = b !== 0 ? a / b : 'Erro: divisão por zero';
        break;
    }
  }
</script>

<h1>Calculadora Simples</h1>

<div style="display: flex; flex-direction: column; max-width: 300px;">
  <input type="number" bind:value={num1} placeholder="Número 1" />
  <input type="number" bind:value={num2} placeholder="Número 2" />

  <div style="display: flex; justify-content: space-between; margin: 10px 0;">
    <button on:click={() => calcular('+')}>+</button>
    <button on:click={() => calcular('-')}>−</button>
    <button on:click={() => calcular('*')}>×</button>
    <button on:click={() => calcular('/')}>÷</button>
  </div>

  <p><strong>Resultado:</strong> {resultado}</p>
</div>

<style>
  input {
    margin: 8px 0;
    padding: 8px;
    font-size: 1rem;
  }

  button {
    flex: 1;
    margin: 0 4px;
    padding: 10px;
    font-size: 1.2rem;
    cursor: pointer;
  }

  p {
    margin-top: 10px;
    font-size: 1.2rem;
  }
</style>



