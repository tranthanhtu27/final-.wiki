**I. Introduction**
   _ 1 What is GitHub?_
GitHub is a web hosting service for projects that use the Git revision control system. A GitHub account with many repositories and participation in diverse projects gives you significant benefits that can change your career.
GitHub provides social networking functionality such as feeds, followers and network graphs for developers to learn from work experience through commit history. If the comment is used to describe the functionality of the code, then the commit message on Git is used to describe the action that Dev has just performed on the code.
    _ 2. History_
GitHub was created by Tom Preston – Werner, Chris Wanstrath and PJ Hyett, written in Ruby on Rails and Erlang languages. And was officially released in April 2008. As of March 2018 GitHub is considered the world's largest programming source code hosting service.
    _ 3.GitHub's Benefits for Programmers_
   Manage source code easily
When you create a repo, the entire source code will be saved on GitHub. From here, you can track and review your progress through comments after each commit and especially multiple people can make a repo.
It helps you to know who committed and what. And help your source code to develop more branches. The principle is that you can branch out to develop projects, but eventually you have to merge back into the Master branch to get a complete project.
   _  4. Beautify your CV_
Source Code is always the best proof to show that you are a real developer. If you have a lot of community contributions or have many categories on Github, it will be a huge advantage over other candidates. Because by uploading your projects here, you have created yourself a very trustworthy personal profile.
**II. C++ Technology**
The C++ programming language is an object-oriented programming language (OOP) developed by Bjarne Stroustrup. C++ is a programming language developed on the basis of the C programming language. Therefore, C++ has both a structured programming style like C and an object-oriented style. In many cases, C++ uses a combination of both styles. Therefore, it is considered a "hybrid" language.
The C++ language is a mid-level programming language. Because it has the properties of both low-level programming languages ​​(Pascal, C...) and high-level programming languages ​​(C#, Java, Python...).
The C++ (C plus plus) programming language has the extension .cpp

**III. Introduction of checkerboard software**
Two-agent, conflicting game (?)): Composed of 1 player, one opponent tries to win over the other in a finite number of moves, each move is made up of words. 1 any state of the match. If after a limited number of moves, if no one has won, it is considered a draw. - Gomoku (also known as Gomoku) is also a type of fighting game, in which each opponent in his turn will choose 1 empty square left on the chessboard (with grid cells available) so that become n children in a row to win ... If n = 3, it has another name, Tic Tac Toe , if you add more rules for it, it can be renamed Penta,Pentix (with pieces) ... In addition, there are rules of the game where it has been proven that the person who goes first has an algorithm to win.
    _ 1. Introduction_
 Program development:
+ The chessboard has an arbitrary size of 3x3;
+ The first chess piece must be played in the center of the chessboard grid.
+ If there are exactly 3 children in a row on a row, you win (diagonal, horizontal, vertical). [*]
+ If there are no places to go, the two sides draw.!

#include<iostream>
using namespace std;

char banco[3][3] = {'1','2','3','4','5','6','7','8','9'};
char nguoichoi='X';
void vebanco(){
	for(int i=0;i<3;i++){
		for(int j=0;j<3;j++){
			cout<<banco[i][j]<<" ";
		}
		cout<<endl;
	}
}
void NhapXO(){
	int n;
	cout<<"\nVui long nhap so voi vi tri tuong ung: ";
	cin>>n;
	switch(n){
		case 1: //n==1
			banco[0][0] = nguoichoi;
			break;
		case 2: //n==2
			banco[0][1] = nguoichoi;
			break;
		case 3: //n==3
			banco[0][2] = nguoichoi;
			break;
		case 4: //n==4
			banco[1][0] = nguoichoi;
			break;
		case 5: //n==5
			banco[1][1] = nguoichoi;
			break;
		case 6: //n==6
			banco[1][2] = nguoichoi;
			break;
		case 7: //n==7
			banco[2][0] = nguoichoi;
			break;
		case 8: //n==8
			banco[2][1] = nguoichoi;
			break;
		case 9: //n==9
			banco[2][2] = nguoichoi;
			break;
	}
}
void LanLuot(){
	if(nguoichoi == 'X')
		nguoichoi = 'O';
	else{
		nguoichoi = 'X';
	}
}
char NguoiThang(){
	if(banco[0][0]=='X' && banco[0][1]=='X' && banco[0][2]=='X')
		return 'X';
	if(banco[1][0]=='X' && banco[1][1]=='X' && banco[1][2]=='X')
		return 'X';
	if(banco[2][0]=='X' && banco[2][1]=='X' && banco[2][2]=='X')
		return 'X';
		
	if(banco[0][0]=='X' && banco[1][0]=='X' && banco[2][0]=='X')
		return 'X';
	if(banco[0][1]=='X' && banco[1][1]=='X' && banco[2][1]=='X')
		return 'X';
	if(banco[0][2]=='X' && banco[1][2]=='X' && banco[2][2]=='X')
		return 'X';
		
	if(banco[2][0]=='X' && banco[1][1]=='X' && banco[0][2]=='X')
		return 'X';
	if(banco[0][0]=='X' && banco[1][1]=='X' && banco[2][2]=='X')
		return 'X';
	//=================================================
	if(banco[0][0]=='O' && banco[0][1]=='O' && banco[0][2]=='O')
		return 'O';
	if(banco[1][0]=='O' && banco[1][1]=='O' && banco[1][2]=='O')
		return 'O';
	if(banco[2][0]=='O' && banco[2][1]=='O' && banco[2][2]=='O')
		return 'O';
		
	if(banco[0][0]=='O' && banco[1][0]=='O' && banco[2][0]=='O')
		return 'O';
	if(banco[0][1]=='O' && banco[1][1]=='O' && banco[2][1]=='O')
		return 'O';
	if(banco[0][2]=='O' && banco[1][2]=='O' && banco[2][2]=='O')
		return 'O';
		
	if(banco[2][0]=='O' && banco[1][1]=='O' && banco[0][2]=='O')
		return 'O';
	if(banco[0][0]=='O' && banco[1][1]=='O' && banco[2][2]=='O')
		return 'O';
	return 'H';
}
int main(){
	cout<<"========== GAME CO CARO =========="<<endl;
	vebanco();
	while(NguoiThang()!='X' && NguoiThang()!='O'){
		NhapXO();
		cout<<endl;
		vebanco();
		if(NguoiThang()=='X'){
			cout<<"\nX thang roi! Hay bat dau tro choi moi";
		}else if(NguoiThang()=='O'){
			cout<<"\nO thang roi! Hay bat dau tro choi moi";
		} 
		LanLuot();
	}
}
![image](https://user-images.githubusercontent.com/73147392/161120010-126c905f-69fd-4ba9-b6ad-5e1f80bda014.png)




