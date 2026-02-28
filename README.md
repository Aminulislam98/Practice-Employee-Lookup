<!-- ⚠️ Important Rule: আগে নিজের সর্বোচ্চ চেষ্টা করো (No Copy-Paste)

দয়া করে সর্বপ্রথম নিজে চেষ্টা করবে — stuck না হলে কোনো solution দেখবে না।
যদি solution দেখতে হয়, শুধু বুঝতে দেখবে, তারপর নিজের হাতে আবার লিখবে।

❌ Solution দেখে Copy-Paste করা সম্পূর্ণ নিষিদ্ধ।
Copy করলে কাজ হয়ে যাবে, কিন্তু শেখা হবে না।



নিচে Full Hint Guide দিলাম (এই প্রজেক্টটা করতে যা যা লাগবে) ✅

0. Setup Hint (সবচেয়ে আগে)
   • script.js ফাইল বানাও
   • index.html এ </body> এর আগে connect করো

Hint code:

<script src="./script.js"></script>


1. Data Hint (৪ জন রাখো)

একটা array বানাও employees নামে—কমপক্ষে ৪ জনের data।

Hint code:
const employees = [
  {
    name: "Tonoy Sharma",
    phone: "01793948085",
    email: "tonoy.sharma@core11.dev",
    profession: "Frontend Learner (Core 11)",
    address: "Dhaka — Mirpur, Bangladesh",
    fb: "https://facebook.com/",
    linkedin: "https://linkedin.com/",
    skills: ["HTML", "Tailwind", "JavaScript", "DOM", "GitHub"],
  },
  {
    name: "Rakib",
    phone: "01837759258",
    email: "rakib@core11.dev",
    profession: "Junior Web Dev (Learner)",
    address: "Sylhet — Zindabazar, Bangladesh",
    fb: "https://facebook.com/",
    linkedin: "https://linkedin.com/",
    skills: ["HTML", "CSS", "Tailwind", "ES6", "Practice"],
  },
  {
    name: "Muhiuddin",
    phone: "01620044069",
    email: "muhiuddin@core11.dev",
    profession: "Web Developer (Trainee)",
    address: "Dhaka — Uttara, Bangladesh",
    fb: "https://facebook.com/",
    linkedin: "https://linkedin.com/",
    skills: ["HTML", "Tailwind", "JavaScript", "Array Methods", "DOM"],
  },
  {
    name: "Mostafijur",
    phone: "01748456508",
    email: "mostafijur@core11.dev",
    profession: "Frontend Learner",
    address: "Sylhet — Beanibazar, Bangladesh",
    fb: "https://facebook.com/",
    linkedin: "https://linkedin.com/",
    skills: ["HTML", "CSS", "Tailwind", "JavaScript", "GitHub"],
  },
];

2. Fixed Password Hint

একটাই password থাকবে: 1891

Hint code:

const MASTER_PASSWORD = "1891";



3. DOM ধরার Hint (id দিয়ে)

HTML এ id আগে থেকেই আছে। এগুলো ধরতে হবে:
• name
• password
• verifyBtn
• clearBtn
• status
• output
• pill
• pillTop

Hint code:

const nameInput = document.getElementById("name");
const passInput = document.getElementById("password");
const verifyBtn = document.getElementById("verifyBtn");
const clearBtn = document.getElementById("clearBtn");
const status = document.getElementById("status");
const output = document.getElementById("output");
const pill = document.getElementById("pill");
const pillTop = document.getElementById("pillTop");



4. Button Click Event Hint

Search/Verify বাটনে click হলে কাজ শুরু হবে।

Hint code:

verifyBtn.addEventListener("click", function () {
// সব logic এখানে
});



5. Input Value নেওয়া (trim ছাড়া)

trim লিখবে না। value যেমন আছে তেমনই নিবে।

Hint code:

const name = nameInput.value;
const password = passInput.value;




6. Validation Hint (empty check)

Name বা password খালি হলে message দেখাও এবং stop করো।

Hint code:

if (name === "") {
status.innerText = "Please enter a name.";
return;
}

if (password === "") {
status.innerText = "Please enter the password.";
return;
}



7. Password Check Hint (===)

Password ভুল হলে “Denied” দেখাও।

Hint code:

if (password !== MASTER_PASSWORD) {
status.innerText = "Access denied: incorrect password.";
pill.innerText = "Denied";
pillTop.innerText = "Denied";
output.innerHTML = "<p>Access Denied.</p>";
return;
}



8. Employee Search Hint (for loop)

Exact name match দিয়ে array থেকে employee খুঁজবে।

Hint code:

let found = null;

for (let i = 0; i < employees.length; i++) {
if (employees[i].name === name) {
found = employees[i];
break;
}
}


9. Not Found Hint

যদি found না পাওয়া যায় → Not Found দেখাও।

Hint code:

if (found === null) {
status.innerText = "No matching employee found (check spelling).";
pill.innerText = "Not Found";
pillTop.innerText = "Not Found";
output.innerHTML = "<p>No Match.</p>";
return;
}


10. Show Result Hint (simple)

found পেলে output এ basic info দেখাও।
skills দেখাতে join(", ") ব্যবহার করো।

Hint code:

status.innerText = "Verified. Record loaded.";
pill.innerText = "Verified";
pillTop.innerText = "Verified";

output.innerHTML = `

  <p><b>Name:</b> ${found.name}</p>
  <p><b>Profession:</b> ${found.profession}</p>
  <p><b>Phone:</b> ${found.phone}</p>
  <p><b>Email:</b> ${found.email}</p>
  <p><b>Address:</b> ${found.address}</p>
  <p><b>Facebook:</b> <a href="${found.fb}" target="_blank">Open</a></p>
  <p><b>LinkedIn:</b> <a href="${found.linkedin}" target="_blank">Open</a></p>
  <p><b>Skills:</b> ${found.skills.join(", ")}</p>
`;



11. Reset Button Hint

Reset চাপলে সব আগের মতো হবে।

Hint code:

clearBtn.addEventListener("click", function () {
nameInput.value = "";
passInput.value = "";
status.innerText = "";
pill.innerText = "Ready";
pillTop.innerText = "Ready";
output.innerHTML = "<p>No record loaded. Search to view details.</p>";
});


12. Debug Hint (console দিয়ে check)

এভাবে step-by-step check করো:

Hint code:

console.log("Name:", name);
console.log("Password:", password);
console.log("Found:", found); -->
