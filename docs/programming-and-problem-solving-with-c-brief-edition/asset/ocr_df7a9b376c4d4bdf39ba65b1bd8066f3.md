```
// Print interpretation of systolic reading
healthProfile << "Blood Pressure Profile " << endl
              << " Systolic: " << systolic
              << " Diastolic: " << diastolic << endl;

if (systolic < 120)
   healthProfile << " Systolic reading is optimal" << endl;
else if (systolic < 130)
   healthProfile << " Systolic reading is normal" << endl;
else if (systolic < 140)
   healthProfile << " Systolic reading is high normal"
                 << endl;
else if (systolic < 160) {
   healthProfile <<
      " Systolic indicates hypertension Stage 1" << endl;
}
else if (systolic < 180)
   healthProfile <<
      " Systolic indicates hypertension Stage 2" << endl;
else {
   healthProfile <<
      " Systolic indicates hypertension Stage 3" << endl;
}

// Print interpretation of diastolic reading
if (diastolic < 80)
   healthProfile << " Diastolic reading is optimal" << endl;
else if (diastolic < 85)
   healthProfile << " Diastolic reading is normal" << endl;
else if (diastolic < 90)
   healthProfile << " Diastolic reading is high normal"
                 << endl;
else if (diastolic < 100) {
   healthProfile <<
      " Diastolic indicates hypertension Stage 1" << endl;
}
else if (diastolic < 110)
   healthProfile <<
      " Diastolic indicates hypertension Stage 2" << endl;
else {
   healthProfile <<
      " Diastolic indicates hypertension Stage 3" << endl;
}
}
```