Welcome to the Lab-Activity-5 wiki!

#https://youtube.com/shorts/fpIFfdUfw4o?si=gTa6zPDLi4ptAiEZ

#Cabrera, Princess Kyle Denise T.
#12-BSCE-02
'
while True:
	grade = input("Please enter the marks(or type 'exit' to fucking quit): ")
	
	if grade == "exit":
		print("Goodbye baby!")
		break
		
	try:
		marks = int(grade)
		
		if marks < 0 or marks > 100:
			print("invalid score!! Please enter a value between 0 and 100.")
		else:
			if marks >= 90:
				grade = "A Grade"
			elif marks >= 80:
				grade = "B Grade"
			elif marks >= 70:
				grade = "C Grade"
			elif marks >= 60:
				grade = "D Grade"
			else:
				grade = "F Grade"
				
			print(f"Marks == {grade}")
			
	except ValueError:
		print("Invalid input. Please enter a number between 0 and 100 or type 'exit' to quit.")