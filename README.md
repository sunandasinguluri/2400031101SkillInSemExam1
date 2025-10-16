import React, { useState } from "react";
import axios from "axios";

const AddPost = () => {
  const [title, setTitle] = useState("");
  const [body, setBody] = useState("");
  const [message, setMessage] = useState("");

  const handleSubmit = async (e) => {
    e.preventDefault();
    setMessage(""); // clear old message

    try {
      const response = await axios.post("https://jsonplaceholder.typicode.com/posts", {
        title,
        body,
        userId: 1, // optional
      });
      console.log("Response:", response.data);
      setMessage("Post submitted successfully!");
      setTitle("");
      setBody("");
    } catch (error) {
      console.error("Error posting data:", error);
      setMessage("Failed to submit post.");
    }
  };

  return (
    <div className="max-w-md mx-auto mt-10 p-6 border rounded-2xl shadow-md">
      <h2 className="text-2xl font-semibold mb-4">Add New Post</h2>

      <form onSubmit={handleSubmit} className="space-y-4">
        <div>
          <label className="block mb-1 font-medium">Title</label>
          <input
            type="text"
            value={title}
            onChange={(e) => setTitle(e.target.value)}
            className="w-full border p-2 rounded-md"
            placeholder="Enter post title"
            required
          />
        </div>

        <div>
          <label className="block mb-1 font-medium">Body</label>
          <textarea
            value={body}
            onChange={(e) => setBody(e.target.value)}
            className="w-full border p-2 rounded-md"
            placeholder="Enter post content"
            rows="4"
            required
          />
        </div>

        <button
          type="submit"
          className="bg-blue-600 text-white px-4 py-2 rounded-md hover:bg-blue-700 transition"
        >
          Submit
        </button>
      </form>

      {message && <p className="mt-4 text-center font-medium">{message}</p>}
    </div>
  );
};

export default AddPost;
