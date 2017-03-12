    `
    // CSCI114 _Lab 1
    //
    // Prathyaksha_Lab_1

    # include <iostream>
    using namespace std;
`
`
       `

       int main()

       {
	    int N1, N2;

	    int ADD1, ADD2, ADD3, ADD4;

	    int SUB1, SUB2, SUB3, SUB4;

	    int MUL1, MUL2, MUL3, MUL4;

	    int PER1, PER2, PER3, PER4;

	    float DIV1, DIV2, DIV3, DIV4;

	    int FD1, SD1, TD1, LD1;

	    int FD2, SD2, TD2, LD2;
`
	
	cout << "Enter two no-zero 4 digits integers: ";
	cin >> N1 , N2;
	
	// extracting the digits information 
	// from each integer
	
	FD1 = N1 % 10;
	N1  = N1 / 10; 
	SD1 = N1 % 10;
	N1  = N1 / 10;
	TD1 = N1 % 10;
	N1  = N1 / 10;
	LD1 = N1;
	
	// cout << FD1 << SD1 << TD1 << LD1 << endl;
	
	FD2 = N2 % 10;
	N2  = N2 / 10;
	SD2 = N2 % 10;
	N2  = N2 / 10;
	TD2 = N2 % 10;
	N2  = N2 / 10;
	LD2 = N2;

	// computing the information
	
	ADD1 = FD1 + FD2;
	ADD2 = SD1 + SD2;
	ADD3 = TD1 + TD2;
	ADD4 = LD1 + LD2;
	
	SUB1 = FD1 - FD2;
	SUB2 = SD1 - SD2;
	SUB3 = TD1 - TD2;
	SUB4 = LD1 - LD2;
	
	MUL1 = FD1 * FD2;
	MUL2 = SD1 * SD2;
	MUL3 = TD1 * TD2;
	MUL4 = LD1 * LD2;
	
	PER1 = FD1 % FD2;
	PER2 = SD1 % SD2;
	PER3 = TD1 % TD2;
	PER4 = LD1 % LD2;
	
	DIV1 = (float) FD1 / FD2;
	DIV2 = (float) SD1 / SD2;
	DIV3 = (float) TD1 / TD2;
	DIV4 = (float) LD1 / LD2;
	
	// display the table
	cout << endl;
	cout << "D1        D2        +        -        *        %        /" << endl;
	cout << "---------------------------------------------------------" << endl;
	
	cout << FD1 << "        ";
	cout << FD2 << "        ";
	cout << ADD1 << "        ";
	cout << SUB1 << "        ";
	cout << MUL1 << "        ";
	cout << PER1 << "        ";
	cout << DIV1;
	cout << endl;
	    	 
    cout << SD1 << "        ";
    cout << SD2 << "        ";
    cout << ADD2 << "        ";
    cout << SUB2 << "        ";
    cout << MUL2 << "        ";
    cout << PER2 << "        ";	
    cout << DIV2 ;
    cout << endl;
      
	cout << TD1 << "        ";
    cout << TD2 << "        ";
    cout << ADD3 << "        ";
    cout << SUB3 << "        ";
    cout << MUL3 << "        ";
    cout << PER3 << "        ";
    cout << DIV3 << "        ";
    cout << endl;
      
    cout << LD1 << "        ";
    cout << LD2 << "        ";
    cout << ADD4 << "        ";
    cout << SUB4 << "        ";
    cout << MUL4 << "        ";
    cout << PER4 << "        ";
    cout << DIV4 << "        ";
    cout << endl;   
}
`
