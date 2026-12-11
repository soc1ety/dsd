# dsd
dead simple dashboard
---
# What is it 
When you want to gather all your services running locally or on a VPS and you don't want to bother with a whole homepage tool such as Dashy.  
Everything is contained in a single ± 150 LoC `.html` file. 

```bash
user@server wc -l index.html
139 index.html
```
---
# Usage
1. Clone the repository:
   ```bash
   git clone https://github.com/soc1ety/dsd
   ```
2. Open `index.html` in a browser to preview it locally.
3. Serve it with any static web server (Nginx, Caddy, Apache, GitHub Pages, etc.).
4. Profit
---
# Add/remove/modify a service

Edit the `services` array in the `<script>` section of `index.html`:

```js
const services = [
  { name: "My Service", url: "https://service.example.com", icon: "" },
];
```

| Field  | Description |
|--------|-------------|
| `name` | Label shown under the tile |
| `url`  | Link opened when the tile is clicked |
| `icon` | *(optional)* URL of an image, e.g. the service's favicon |

The colors can be changed through the CSS variables at the top of the `<style>` block (`--bg`, `--surface`, `--accent`, ...).

---
# License

"do whatever you want with it I don't really care" license 
---
# Screenshot
![Dashboard Screenshot](./images/dsd.png)
