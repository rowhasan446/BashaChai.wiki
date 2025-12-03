
# Coding Standards for BashaChai  
**Next.js | JSX | 4-Person Team**

---

## Official Coding Standards (Must Follow)

| # | Rule |
|---|------|
| 1 | Use `.jsx` or `.tsx` for all components<br>**Example**: `PropertyCard.jsx`, `Header.tsx` |
| 2 | Name components in **PascalCase**<br>**Example**: `Header`, `PropertyCard`, `AddPropertyForm` |
| 3 | Use **kebab-case** for file and folder names<br>**Example**: `app/properties/add-property/page.jsx` |
| 4 | One component per file — only one `export default` |
| 5 | Always use **functional components** with React Hooks<br>No class components allowed |
| 6 | Use **camelCase** for function and variable names<br>**Example**: `handleLogin`, `userName`, `propertyList` |
| 7 | Use **arrow functions** for event handlers<br>`const handleSubmit = () => { ... }` |
| 8 | Keep JSX clean — extract complex logic to separate functions<br>Do not write long `if/else` or loops inside JSX |
| 9 | Use **Tailwind CSS** for all styling<br>No external CSS files unless absolutely necessary |
| 10 | All pages must be **responsive**<br>Use `sm:`, `md:`, `lg:` breakpoints |
| 11 | Use `'use client'` only when needed<br>Keep server components by default |
| 12 | Always use environment variables from `.env.local`<br>**Example**: `process.env.MONGODB_URI`, `process.env.NEXT_PUBLIC_API_URL` |

---

**Approved by Team BashaChai**  
Rownak Hasan Joy • Sajiah Islam Chowdhury • Mahin Ahmed • Ahatesam Ahamed