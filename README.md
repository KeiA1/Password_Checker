# Password_Checker
#--- Password policy ---
Min_length = 12
Good_length = 16
Max_length = 128 


#checking the password length 
def password_length(password): 
	if len(password) < Min_length:  
		return "Password is too short"

	if len(password) < Good_length:  
		return "Password length is perfect."
	
	if len(password) <= Max_length: 
		return "Password length is strong."
	return "Password is too long."


#checking the special characters
def character_checker(password):
	min_speacial = 1

	special_characters = ['!', '@', '#', '$', '%']
	count = 0
	for char in special_characters: 
			if char in password:
				count +=1
	if count < 4: 
		return "Not enough special characters"
	elif count > 4: 
		return "Enough special characters"
 

def has_repeating_characters(password): 
	for i in range(1, len(password)): 
		if password[i] == password[i -1]: 
			return True
	return False 


password = input("Please enter your password: ")
print(password_length(password), character_checker(password), has_repeating_characters(password))
