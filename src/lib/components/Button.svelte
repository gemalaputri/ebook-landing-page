<script>
  import { loadStripe } from '@stripe/stripe-js';
  import { PUBLIC_STRIPE_API_KEY } from '$env/static/public';

  let { children, ...props } = $props();

  async function onclick() {
    console.log('Button clicked');
    const stripe = await loadStripe(PUBLIC_STRIPE_API_KEY);

    const response = await fetch('/api/checkout', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
    });
    console.log('🚀 ~ onclick ~ response:', response);

    const { url } = await response.json();

    window.location.href = url;
  }
</script>

<button {...props} {onclick}>{@render children()}</button>

<style>
  button {
    font-size: 23px;
    padding: 20px 24px;
    border: 1px solid white;
    cursor: pointer;
    background-color: black;
    color: white;
    text-transform: uppercase;
    transition: all 0.3s;
  }
  button:hover {
    background-color: white;
    color: black;
    border: 1px solid black;
  }
</style>
