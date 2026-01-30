# Chamblee-City-Complain
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>City of Chamblee | Customer Complaint Form</title>
  <style>
    body {
      font-family: Arial, Helvetica, sans-serif;
      background-color: #f4f6f8;
      margin: 0;
      padding: 0;
    }

    header {
      background-color: #003b5c;
      color: white;
      padding: 20px;
      text-align: center;
    }

    .container {
      max-width: 800px;
      margin: 40px auto;
      background: white;
      padding: 30px;
      border-radius: 8px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
    }

    h2 {
      margin-top: 0;
      color: #003b5c;
    }

    label {
      display: block;
      margin-top: 15px;
      font-weight: bold;
    }

    input, select, textarea {
      width: 100%;
      padding: 10px;
      margin-top: 6px;
      border: 1px solid #ccc;
      border-radius: 4px;
      font-size: 14px;
    }

    textarea {
      resize: vertical;
      min-height: 120px;
    }

    .checkbox {
      margin-top: 15px;
    }

    button {
      margin-top: 25px;
      padding: 12px 20px;
      background-color: #003b5c;
      color: white;
      border: none;
      border-radius: 4px;
      font-size: 16px;
      cursor: pointer;
    }

    button:hover {
      background-color: #005a87;
    }

    footer {
      text-align: center;
      padding: 15px;
      font-size: 13px;
      color: #666;
    }
  </style>
</head>
<body>

  <header>
    <h1>City of Chamblee</h1>
    <p>Customer Complaint Submission Portal</p>
  </header>

  <div class="container">
    <h2>Submit a Complaint</h2>
    <p>Please complete the form below to report a concern or issue. All submissions are reviewed by the appropriate city department.</p>

    <form>
      <label for="name">Full Name</label>
      <input type="text" id="name" name="name" placeholder="Enter your full name" required />

      <label for="email">Email Address</label>
      <input type="email" id="email" name="email" placeholder="Enter your email address" required />

      <label for="phone">Phone Number</label>
      <input type="tel" id="phone" name="phone" placeholder="Optional" />

      <label for="category">Complaint Category</label>
      <select id="category" name="category" required>
        <option value="">-- Select a Category --</option>
        <option value="public-works">Public Works</option>
        <option value="code-enforcement">Code Enforcement</option>
        <option value="police">Police Services</option>
        <option value="utilities">Utilities</option>
        <option value="parks">Parks & Recreation</option>
        <option value="other">Other</option>
      </select>

      <label for="location">Location of Issue</label>
      <input type="text" id="location" name="location" placeholder="Street address or nearby landmark" required />

      <label for="description">Description of Complaint</label>
      <textarea id="description" name="description" placeholder="Please describe the issue in detail" required></textarea>

      <div class="checkbox">
        <input type="checkbox" id="anonymous" name="anonymous" />
        <label for="anonymous">Submit anonymously</label>
      </div>

      <button type="submit">Submit Complaint</button>
    </form>
  </div>

  <footer>
    &copy; 2026 City of Chamblee. All rights reserved.
  </footer>

</body>
</html>
