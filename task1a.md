# Please write your answers for Task 1A here ...

# Activity 1
Kairavi-Malik


# Activity 2
/home/Kairavi-Malik


# Activity 3
wget "https://docs.google.com/spreadsheets/u/0/d/1SnD-43TWlYfrxzpXl2IpzP7NOj9pdeev/edit?usp=sheets_home&ths=true&rtpof=true" -O myfirsttask.xlsx


# Activity 4
cd task1 && xlsx2csv myfirsttask.xlsx -s 1 | cut -d',' -f2- > scores1.csv && grep -v srl scores1.csv > cleaned.csv


# Activity 5
cleaned_df[cleaned_df['state'] == 'Tamil Nadu']['centre'].nunique()
#answer
3
