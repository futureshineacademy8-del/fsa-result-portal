<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Future Shine Academy - Official Statement of Marks</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Great+Vibes&display=swap');

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: 'Inter', sans-serif;
}

body {
  background: #e2e8f0;
  color: #1e293b;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.portal-container {
  width: 100%;
  max-width: 500px;
  background: #ffffff;
  border-radius: 12px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
  overflow: hidden;
  border: 1px solid #cbd5e1;
}

.official-header {
  background: #1e3a8a;
  color: #ffffff;
  padding: 24px 20px;
  text-align: center;
  border-bottom: 4px solid #f59e0b;
}

.official-header h1 {
  font-size: 20px;
  font-weight: 700;
  letter-spacing: 0.5px;
  text-transform: uppercase;
  margin-bottom: 4px;
}

.official-header p {
  font-size: 12px;
  color: #93c5fd;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.form-body {
  padding: 25px 24px;
}

.form-title {
  font-size: 14px;
  font-weight: 600;
  color: #475569;
  text-align: center;
  margin-bottom: 20px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.input-group {
  margin-bottom: 16px;
}

.input-group label {
  display: block;
  font-size: 12px;
  font-weight: 600;
  color: #334155;
  margin-bottom: 6px;
  text-transform: uppercase;
}

.input-group input {
  width: 100%;
  padding: 11px 14px;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  font-size: 14px;
  outline: none;
  background: #f8fafc;
  transition: all 0.2s ease;
}

.input-group input:focus {
  border-color: #1e3a8a;
  background: #ffffff;
  box-shadow: 0 0 0 3px rgba(30, 58, 138, 0.1);
}

.verify-btn {
  width: 100%;
  padding: 12px;
  background: #1e3a8a;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  transition: background 0.2s ease;
  margin-top: 10px;
}

.verify-btn:hover {
  background: #1e40af;
}

#result-section {
  margin-top: 20px;
}

.report-card {
  background: #fff;
  border: 2px solid #1e3a8a;
  border-radius: 8px;
  padding: 20px;
  position: relative;
}

.report-card::before {
  content: "OFFICIAL RECORD";
  position: absolute;
  top: 10px;
  right: 10px;
  font-size: 9px;
  font-weight: 700;
  color: #cbd5e1;
  letter-spacing: 1px;
}

.report-title {
  font-size: 16px;
  font-weight: 700;
  color: #1e3a8a;
  text-align: center;
  margin-bottom: 15px;
  padding-bottom: 8px;
  border-bottom: 1px dashed #cbd5e1;
}

.marksheet-table {
  width: 100%;
  border-collapse: collapse;
  margin-bottom: 15px;
}

.marksheet-table th, .marksheet-table td {
  padding: 8px 10px;
  font-size: 13px;
  border: 1px solid #e2e8f0;
  text-align: left;
}

.marksheet-table th {
  background: #f1f5f9;
  color: #334155;
  font-weight: 600;
}

.marksheet-table td {
  color: #0f172a;
}

.status-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #f8fafc;
  padding: 10px 12px;
  border-radius: 6px;
  border: 1px solid #e2e8f0;
  font-size: 13px;
  margin-bottom: 15px;
}

.status-pass {
  color: #15803d;
  font-weight: 700;
}

.status-fail {
  color: #b91c1c;
  font-weight: 700;
}

.signature-section {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-top: 20px;
  padding-top: 15px;
  border-top: 1px solid #e2e8f0;
}

.stamp-box {
  font-size: 11px;
  color: #64748b;
  font-style: italic;
}

.sign-box {
  text-align: center;
}

.sign-font {
  font-family: 'Great Vibes', cursive;
  font-size: 26px;
  color: #1e3a8a;
  margin-bottom: -5px;
}

.sign-line {
  width: 130px;
  border-top: 1px solid #334155;
  margin-top: 4px;
}

.sign-title {
  font-size: 11px;
  font-weight: 600;
  color: #334155;
  margin-top: 3px;
}

.print-btn {
  width: 100%;
  padding: 10px;
  background: #059669;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  transition: background 0.2s ease;
  margin-top: 15px;
}

.print-btn:hover {
  background: #047857;
}

.absent-remark {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #b91c1c;
  padding: 8px 10px;
  text-align: center;
  font-weight: 600;
  font-size: 12px;
  border-radius: 4px;
  margin-bottom: 15px;
}

.error-notice {
  background: #fffbeb;
  border: 1px solid #fde68a;
  color: #b45309;
  padding: 10px;
  text-align: center;
  font-size: 13px;
  font-weight: 500;
  border-radius: 6px;
}

.footer-info {
  text-align: center;
  margin-top: 20px;
  font-size: 11px;
  color: #64748b;
}

@media print {
  body {
    background: #ffffff;
  }
  .portal-container {
    border: none;
    box-shadow: none;
    max-width: 100%;
  }
  .official-header, .form-title, .input-group, .verify-btn, .print-btn, .footer-info {
    display: none !important;
  }
  .report-card {
    border: 2px solid #000 !important;
    box-shadow: none;
  }
}
</style>
</head>

<body>

<div class="portal-container">
  <div class="official-header">
    <h1>Future Shine Academy</h1>
    <p>Inderlok • Verification & Result Portal</p>
  </div>

  <div class="form-body">
    <div class="form-title">Student Score Verification</div>

    <div class="input-group">
      <label for="student-id">Student Registration ID</label>
      <input type="text" id="student-id" placeholder="e.g. ABC123" autocomplete="off">
    </div>

    <div class="input-group">
      <label for="security-pass">Security Passcode</label>
      <input type="password" id="security-pass" placeholder="Enter security key">
    </div>

    <button class="verify-btn" onclick="generateReportCard()">View Marksheet</button>

    <div id="result-section"></div>
  </div>
</div>

<div class="footer-info">Authorized Academic Portal © 2026</div>

<script>
function getGrade(marks) {
  if (marks >= 19) return "A1 ⭐";
  if (marks >= 17) return "A2";
  if (marks >= 15) return "B1";
  if (marks >= 13) return "B2";
  if (marks >= 11) return "C1";
  if (marks >= 9)  return "C2";
  if (marks >= 7)  return "D ✅ Pass";
  return "E ❌ Fail";
}

function generateReportCard() {
  let id = document.getElementById("student-id").value.trim();
  let pass = document.getElementById("security-pass").value.trim();
  let resultDiv = document.getElementById("result-section");

  if (pass !== "57520") {
    resultDiv.innerHTML = `<div class="error-notice">⚠️ Authentication Failed: Invalid Security Passcode.</div>`;
    return;
  }

  if (id === "") {
    resultDiv.innerHTML = `<div class="error-notice">⚠️ Please provide a valid Student ID.</div>`;
    return;
  }

  let database = {
    "119": ["Amreen", "18"],
    "249": ["Sahil", 27],
    "316": ["Ali", 19],
    "41": ["Suleman", 15],
    "574": ["Naved", 16],
    "650": ["Aliya", 10],
    "773": ["Ayesha", 11],
    "818": ["Hasan", "9"],
    "917": ["Ahmed", "18"],
    "1051": ["Uzaif", "Absent"],
    "1126": ["Ayan", 18],
    "1242": ["Samad", 11],
    "1355": ["Sheza", 8]
  };

  if (database[id]) {
    let studentName = database[id][0];
    let marksObtained = database[id][1];

    if (marksObtained === "Absent") {
      resultDiv.innerHTML = `
        <div class="report-card">
          <div class="report-title">Statement of Marks</div>
          <table class="marksheet-table">
            <tr><th>Student Name</th><td>${studentName}</td></tr>
            <tr><th>Registration ID</th><td>${id}</td></tr>
            <tr><th>Subject</th><td>English Speaking</td></tr>
            <tr><th>Max Marks</th><td>20</td></tr>
            <tr><th>Marks Obtained</th><td><b>ABSENT</b></td></tr>
            <tr><th>Percentage</th><td>0.0%</td></tr>
            <tr><th>Performance Grade</th><td>E ❌ Fail</td></tr>
          </table>
          <div class="absent-remark">⚠️ Remark: Candidate was absent on examination day.</div>
          
          <div class="status-row">
            <span>Final Result Status:</span>
            <span class="status-fail">FAIL</span>
          </div>

          <div class="signature-section">
            <div class="stamp-box">Computer Generated Report<br>Future Shine Academy, Inderlok</div>
            <div class="sign-box">
              <div class="sign-font">Adil</div>
              <div class="sign-line"></div>
              <div class="sign-title">Head of Teacher</div>
            </div>
          </div>

          <button class="print-btn" onclick="window.print()">🖨️ Print Marksheet</button>
        </div>
      `;
      return;
    }

    let maxMarks = 20;
    let percentage = (marksObtained / maxMarks) * 100;
    let gradeLabel = getGrade(marksObtained);
    let isPassed = marksObtained >= 7; 
    let finalStatusClass = isPassed ? "status-pass" : "status-fail";
    let finalStatusText = isPassed ? "PASS" : "FAIL";

    resultDiv.innerHTML = `
      <div class="report-card">
        <div class="report-title">Statement of Marks</div>
        
        <table class="marksheet-table">
          <tr>
            <th>Student Name</th>
            <td>${studentName}</td>
          </tr>
          <tr>
            <th>Registration ID</th>
            <td>${id}</td>
          </tr>
          <tr>
            <th>Subject</th>
            <td>English Speaking</td>
          </tr>
          <tr>
            <th>Max Marks</th>
            <td>${maxMarks}</td>
          </tr>
          <tr>
            <th>Marks Obtained</th>
            <td><b>${marksObtained}</b></td>
          </tr>
          <tr>
            <th>Percentage</th>
            <td>${percentage.toFixed(1)}%</td>
          </tr>
          <tr>
            <th>Performance Grade</th>
            <td>${gradeLabel}</td>
          </tr>
        </table>

        <div class="status-row">
          <span>Final Result Status:</span>
          <span class="${finalStatusClass}">${finalStatusText}</span>
        </div>

        <div class="signature-section">
          <div class="stamp-box">Computer Generated Report<br>Future Shine Academy, Inderlok</div>
          <div class="sign-box">
            <div class="sign-font">Adil</div>
            <div class="sign-line"></div>
            <div class="sign-title">Head of Teacher</div>
          </div>
        </div>

        <button class="print-btn" onclick="window.print()">🖨️ Print / Save as PDF</button>
      </div>
    `;

  } else {
    resultDiv.innerHTML = `<div class="error-notice">❌ Record not found against Registration ID: ${id}</div>`;
  }
}
</script>

</body>
</html>
