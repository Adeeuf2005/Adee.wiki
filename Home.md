Welcome to the Adee wiki!
<!DOCTYPE html>
<html>

<head>
  <title>SIGNUP PAGE</title>
</head>

<body>
  <style>
    body {
      background-image: url(cc.jpg);
      text-align: center;
      background-size: 1500px;
    }
    h1{
      color: white;
      background-color: black;
      text-align: center;
      font-size: 50px;
      margin: 50px;
    }
    input{
      border: 140px;
      margin: none;
      padding: 7px;
      border-radius: 7px;
      background-color: darkgrey;
      padding-right: 200px;
      border-color: blue;
      
    }
    button{
      border: none;
      margin: none;
      padding: 7px;
      border-radius: 7px;
      background-color: black;
      color: white;
    }
    label{
      color: black;
      font-size: 18px;
      font-family:'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif
      
    }
  </style>
  <marquee behviour="scroll" direction="left">
    Application deadline is on 20th of may 2024!
  </marquee>
  <H1>
    SIGNUP PAGE
  </H1>
  <form>
    <label>
      First Name:
    </label><br>
    <input type="text" name="fname" placeholder="input your first name" required><br>
    <label>
      Last Name:
    </label><br>
    <input type="text" name="lname" placeholder="input your Last name" required><br><br>
    <label>
      Email Address:
    </label><br>
    <input type="email" name="email" placeholder="input your email address" required><br><br>
    <label>
      Phone Number:
    </label><br>
    <input type="number" name="pno" placeholder="input your phone number" required><br><br>
    <label>
      Gender:
    </label><br>
    <label>
      Male
    </label>
    <input type="radio" name="gender" value="male" required>
    <label>
      Female
    </label>
    <input type="radio" name="gender" value="female" required><br><br>
    <label>
      Date of Birth :
    </label><br>
    <input type="date" name="dob" required><br><br>
    <label>
      State of Residence :
    </label><br>
    <select>
      <option> Select </option>
      <option> ABIA </option>
      <option> ADAMAWA </option>
      <option> AKWA IBOM </option>
      <option> ANAMBRA </option>
      <option> BAUCHI </option>
      <option> BAYELSA </option>
      <option> BENUE </option>
      <option> BORNO </option>
      <option> CROSS RIVER </option>
      <option> DELTA </option>
      <option> EBONYI </option>
      <option> EDO </option>
      <option> EKITI </option>
      <option> ENUGU </option>
      <option> FCT </option>
      <option> GOMBE </option>
      <option> IMO </option>
      <option> JIGAWA </option>
      <option> KADUNA </option>
      <option> KANO </option>
      <option> KATSINA </option>
      <option> KEBBI </option>
      <option> KOGI </option>
      <option> KWARA </option>
      <option> LAGOS </option>
      <option> NASSARAWA </option>
      <option> NIGER </option>
      <option> OGUN </option>
      <option> ONDO </option>
      <option> OSUN </option>
      <option> OYO </option>
      <option> PLATUE </option>
      <option> RIVERS </option>
      <option> SOKOTO </option>
      <option> TARABA </option>
      <option> YOBE </option>
      <option> ZAMFARA </option>
      
    </select><br><br>

    <label>
      Password:
    </label><br>
    <input type="password" name="pass" placeholder=" input your password" required><br><br>
    <label>
      Comfirm Password:
    </label><br>
    <input type="password" name="cpass" placeholder=" input your password" required><br><br>
    <button type="submit">
      SUBMIT
      </button><br><br>
    <p>
      Already have an account? <a href="login.html">Login</a>
    </p>
    
  </form>
</body>

</html>
