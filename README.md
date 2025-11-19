# 🖼️ React Picsum Gallery with Pagination

This is a basic React application that fetches images from the **Picsum API** (`https://picsum.photos/`) and displays them in a gallery format with **pagination** controls.

---

## ✨ Features

* **Fetches Images:** Retrieves a list of images (10 per page) using the `axios` library.
* **Dynamic Pagination:** Allows navigation between pages using "Prev" and "Next" buttons.
* **Loading State:** Displays a "Loading..." message while new data is being fetched.
* **Image Card Component:** Uses a separate `Card` component to display each image, its author, and a link to the original source.
* **Responsive Design:** Uses Tailwind CSS classes (implied by the class names like `bg-black`, `flex-wrap`, `h-screen`, etc.).

---

## 💻 Technology Stack

* **React:** For building the user interface.
* **Axios:** For making HTTP requests to the Picsum API.
* **Tailwind CSS (Implied):** Used for styling (based on class names like `bg-black`, `text-amber-400`, etc.).

---

## 📁 Project Structure

```
/src
├─ components
│ └─ Card.jsx
├─ App.jsx
├─ main.jsx
└─ index.css

/public
package.json
tailwind.config.js
README.md
```

This project consists of two main React components:

### 1. `App.jsx`

The main application component handles the state, data fetching, and layout.

* It uses the `useState` hook to manage the list of images (`userData`) and the current page number (`index`).
* The `useEffect` hook calls the `getData` function whenever the `index` (page number) changes.
* The `getData` function uses `axios` to fetch 10 images for the current page from the endpoint:
    `https://picsum.photos/v2/list?page=${index}&limit=10`
* It renders the main gallery container, the images (mapped to `Card` components), and the pagination buttons.

### 2. `components/Card.jsx`

A reusable functional component responsible for rendering an individual image item.

* It receives the image data (`elem`) as a prop.
* It displays the image using `elem.download_url` and the author's name (`elem.author`).
* The image is wrapped in an anchor tag that links to the image's source page (`elem.url`) and opens in a new tab.

---

## 🚀 Setup and Running Locally

1.  **Clone the repository** (Assuming this code is part of a larger project):
    ```bash
    git clone [your-repo-link]
    cd [your-project-directory]
    ```

2.  **Install dependencies**:
    ```bash
    npm install
    # or
    yarn install
    ```
    *Note: This project requires `react`, `react-dom`, and `axios` to be installed.*

3.  **Run the application**:
    ```bash
    npm start
    # or
    yarn start
    ```

The application should now be running in your browser, typically at `http://localhost:3000`.

---

## 🔑 Key Code Snippets

### Data Fetching in `App.jsx`

```javascript
const getData = async () => {
    const response = await axios.get(
      `https://picsum.photos/v2/list?page=${index}&limit=10`
    );
    setUserData(response.data);
  };

useEffect(function(){
    getData()
  },[index]) // Re-runs the effect whenever 'index' changes
