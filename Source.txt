#include<iostream>
#include<Windows.h>
#include<string>
#include<fstream>
#include<conio.h>
using namespace std;

class Passport;
class Booking;
class FlightDetails;

const int Total_planes = 5;       // Maximum number of planes at airport
const int Total_seats = 25;       // Maximum number of seats in a plane
bool register_user = false;
bool adminregister = false;
void verifyFinancialDetail();           //non-member function
string l_destinations[5] = { "Lahore","Islamabad","Peshawer","Karachi","Quetta" };        //local destinations
string i_destinations[25] = { "USA", "UK", "China", "Japan", "Germany", "France", "Canada", "Brazil", "Russia", "India", "Australia", "Italy", "SouthKorea", "Spain", "Netherlands", "Mexico", "Indonesia", "Turkey", "Switzerland", "SaudiArabia","Thiland","Bangladesh","Algeria","Dubai","Azerbaijan" };   //international destinations

int cancel=0;                       //uses if the seat is cancel


class FlightDetails
{
private:
	string destination;         //locally or internationaly
	string city_from;           //from which city 
	string city_to;
	int departure_time;             //departure time
	int arrival_time;               //Arrival time
	int total_time;                 //total_time
	int dist;                   //distance between detinations
	int totalprice;
public:
	FlightDetails()
	{


		destination = '\0';
		city_from = "";
		city_to = "";
		departure_time = 0;
		arrival_time = 0;
		dist = 0;
		totalprice = 0;
	}

	FlightDetails(string d, string c_f, string c_t, int d_f, int d_t, int dis, int t)
	{
		destination = d;
		city_from = c_f;
		city_to = c_t;
		departure_time = d_f;
		arrival_time = d_t;
		dist = dis;
		totalprice = t;
	}
	string getdestination()
	{
		return destination;
	}
	void setdestination(string d)
	{
		destination = d;
	}
	string getcityfrom()
	{
		return city_from;
	}
	void setcityfrom(string c)
	{
		city_from = c;
	}
	string getcityto()
	{
		return city_to;
	}
	void setcityto(string c)
	{
		city_to = c;
	}
	int getdeparturetime()
	{
		return departure_time;
	}
	void setdeparturetime(bool d)
	{
		departure_time = d;
	}
	int getarrivaltime()
	{
		return arrival_time;
	}
	void setarrivaltime(bool d)
	{
		arrival_time = d;
	}
	int getdistance()
	{
		return dist;
	}
	void setdistance(bool d)
	{
		dist = d;
	}


	void scheduleDetails()
	{
		int choice;

		cout << "\t\tOur Airline can travel International as well as local" << endl;
		cout << "\t\tDo you want to book international or local flight: " << endl;
		cout << "\t\tPress 1 for Interational Flights Schedule. " << endl;
		cout << "\t\tPress 2 for Local Flights Shedule. " << endl;
		cin >> choice;

		switch (choice)
		{

		case 1:
		{
			setdestination("local");

			cout << "\t\t--------------------------------International Schedule Of Flights--------------------------------" << endl;

			cout << "\t\tInternational Countries are: " << endl;
			for (int i = 0; i < 20; i++)
			{
				cout << i_destinations[i];
				if (i < 19)
				{
					cout << " ,";
				}
			}
			cout << endl;

			int choose;
		city:
			cout << "\t\tCity From: ";
			cin >> city_from;

			if (city_from == "Lahore" || city_from == "lahore" || city_from == "Islamabad" || city_from == "islamabad" || city_from == "Quetta" || city_from == "quetta" || city_from == "Karachi" || city_from == "karachi" || city_from == "Peshawer" || city_from == "Peshawer")
			{
				choose = 1;
			}
			else
			{
				cout << "Again enter the city from you want to go: " << endl;
				goto city;
			}

			cout << "\t\tCountry To: ";
			cin >> city_to;

			//  ----------------Pakistan to any Country-------------------------
			if (choose == 1 && city_to == "USA" || city_to == "usa")
			{
				cout << "\t\tPakistan-PAK to USA" << endl;
				total_time = 1175;
				dist = 12170;
				departure_time = 0300;
				arrival_time = 1035;

				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}

				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));


				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " am" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " pm" << endl;

			}
			else if (choose == 1 && city_to == "UK" || city_to == "uk")               //2nd international country
			{
				cout << "\t\tPakistan-PAK to UK" << endl;
				total_time = 540;
				dist = 6110;
				departure_time = 0600;
				arrival_time = 0300;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}
				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " am" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " pm" << endl;

			}
			else if (choose == 1 && city_to == "China" || city_to == "china")
			{
				cout << "\t\tPakistan-PAK to UK" << endl;
				total_time = 366;
				dist = 3291;
				departure_time = 0500;
				arrival_time = 1000;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}
				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " pm" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " pm" << endl;

			}
			else if (choose == 1 && city_to == "Japan" || city_to == "japan")              //4th international country
			{
				cout << "\t\tPakistan-PAK to Japan" << endl;
				total_time = 441;
				dist = 6410;
				departure_time = 1200;
				arrival_time = 0741;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}

				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " pm" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " pm" << endl;

			}
			else if (choose == 1 && city_to == "Germany" || city_to == "germany")
			{
				cout << "\t\tPakistan-PAK to Germany" << endl;
				total_time = 387;
				dist = 4449;
				departure_time = 1100;
				arrival_time = 0527;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}
				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " pm" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " am" << endl;

			}
			else if (choose == 1 && city_to == "France" || city_to == "france")                       //6th international country
			{
				cout << "\t\tPakistan-PAK to France" << endl;
				total_time = 390;
				dist = 5943;
				departure_time = 1200;
				arrival_time = 0630;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}
				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " pm" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " pm" << endl;

			}
			else if (choose == 1 && city_to == "Canada" || city_to == "canada")
			{
				cout << "\t\tPakistan-PAK to Canada" << endl;
				total_time = 759;
				dist = 6515;
				departure_time = 1200;
				arrival_time = 1239;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}
				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " am" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " pm" << endl;

			}
			else if (choose == 1 && city_to == "Brazil" || city_to == "brazil")                     //8th international country
			{
				cout << "\t\tPakistan-PAK to Brazil" << endl;
				total_time = 1007;
				dist = 10904;
				departure_time = 1200;
				arrival_time = 1247;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}
				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " pm" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " pm" << endl;

			}
			else if (choose == 1 && city_to == "Russia" || city_to == "russia")
			{
				cout << "\t\tPakistan-PAK to Russia" << endl;
				total_time = 317;
				dist = 4337;
				departure_time = 0700;
				arrival_time = 1217;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}
				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " pm" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " am" << endl;

			}
			else if (choose == 1 && city_to == "India" || city_to == "india")                 //10th international country
			{
				cout << "\t\tPakistan-PAK to India" << endl;
				total_time = 135;
				dist = 1264;
				departure_time = 0400;
				arrival_time = 0615;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}

				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " am" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " am" << endl;

			}
			else if (choose == 1 && city_to == "Australia" || city_to == "australia")
			{
				cout << "\t\tPakistan-PAK to Australia" << endl;
				total_time = 675;
				dist = 9223;
				departure_time = 1145;
				arrival_time = 1001;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}

				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " pm" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " am" << endl;

			}
			else if (choose == 1 && city_to == "Italy" || city_to == "italy")               //12th international country
			{
				cout << "\t\tPakistan-PAK to Italy" << endl;
				total_time = 375;
				dist = 5171;
				departure_time = 0100;
				arrival_time = 0715;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}
				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " pm" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " pm" << endl;

			}
			else if (choose == 1 && city_to == "southkorea" || city_to == "SouthKorea")
			{
				cout << "\t\tPakistan-PAK to South Korea" << endl;
				total_time = 395;
				dist = 5394;
				departure_time = 0600;
				arrival_time = 1235;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}

				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " am" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " pm" << endl;

			}
			else if (choose == 1 && city_to == "Spain" || city_to == "spain")              //14th international country
			{
				cout << "\t\tPakistan-PAK to Spain" << endl;
				total_time = 480;
				dist = 6542;
				departure_time = 0700;
				arrival_time = 0300;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}
				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " pm" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " am" << endl;

			}
			else if (choose == 1 && city_to == "Netherlands" || city_to == "netherlands")
			{
				cout << "\t\tPakistan-PAK to Netherlands" << endl;
				total_time = 415;
				dist = 5658;
				departure_time = 0500;
				arrival_time = 1155;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}

				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}
			else if (choose == 1 && city_to == "Mexico" || city_to == "mexico")                       //16th international country
			{
				cout << "\t\tPakistan-PAK to Mexico" << endl;
				total_time = 1080;
				dist = 15106;
				departure_time = 0420;
				arrival_time = 1020;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}
				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " am" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " pm" << endl;

			}
			else if (choose == 1 && city_to == "Indonesia" || city_to == "indonesia")
			{
				cout << "\t\tPakistan-PAK to Indonesia" << endl;
				total_time = 427;
				dist = 5847;
				departure_time = 1115;
				arrival_time = 0615;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}
				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " pm" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " am" << endl;

			}
			else if (choose == 1 && city_to == "Turkey" || city_to == "turkey")                     //18th international country
			{
				cout << "\t\tPakistan-PAK to Turkey" << endl;
				total_time = 380;
				dist = 2073;
				departure_time = 1030;
				arrival_time = 0400;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}
				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " am" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " pm" << endl;

			}
			else if (choose == 1 && city_to == "Switzerland" || city_to == "switzerland")
			{
				cout << "\t\tPakistan-PAK to Switzerland" << endl;
				total_time = 600;
				dist = 5478;
				departure_time = 0250;
				arrival_time = 1250;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}
				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " pm" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " am" << endl;

			}
			else if (choose == 1 && city_to == "SaudiArabia" || city_to == "saudiarabia")                 //20th international country
			{
				cout << "\t\tPakistan-PAK to Saudi Arabia" << endl;
				total_time = 270;
				dist = 2505;
				departure_time = 0620;
				arrival_time = 1030;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}
				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " am" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " am" << endl;

			}
			else if (choose == 1 && city_to == "Thiland" || city_to == "thiland")
			{
				cout << "\t\tPakistan-PAK to Thiland" << endl;
				total_time = 295;
				dist = 3600;
				departure_time = 0705;
				arrival_time = 1100;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}
				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " am" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " am" << endl;

			}
			else if (choose == 1 && city_to == "Bangladesh" || city_to == "bangladesh")               //22th international country
			{
				cout << "\t\tPakistan-PAK to Bangladesh" << endl;
				total_time = 205;
				dist = 2208;
				departure_time = 0205;
				arrival_time = 0520;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}
				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " pm" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " pm" << endl;

			}
			else if (choose == 1 && city_to == "Algeria" || city_to == "algeria")
			{
				cout << "\t\tPakistan-PAK to Algeria" << endl;
				total_time = 480;
				dist = 6485;
				departure_time = 0500;
				arrival_time = 0100;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}
				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " pm" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " am" << endl;

			}
			else if (choose == 1 && city_to == "Dubai" || city_to == "dubai")              //24th international country
			{
				cout << "\t\tPakistan-PAK to Dubai" << endl;
				total_time = 210;
				dist = 1538;
				departure_time = 0745;
				arrival_time = 1015;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}
				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " am" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " am" << endl;

			}
			else if (choose == 1 && city_to == "Azerbaijan" || city_to == "azerbaijan")
			{
				cout << "\t\tPakistan-PAK to Azerbaijan" << endl;
				total_time = 275;
				dist = 2249;
				departure_time = 0100;
				arrival_time = 0535;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.35));
				}
				totalprice = (((total_time / 60) * 20000) + ((total_time / 60) * 20000 * 0.1));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " pm" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " pm" << endl;

			}






			break;
		}
		case 2:
		{
			setdestination("local");

			cout << "\t\t--------------------------------Local Schedule Of Flights--------------------------------" << endl;

			cout << "\t\tLocal Cities are: " << endl;
			for (int i = 0; i < 5; i++)
			{
				cout << l_destinations[i];
				if (i < 4)
				{
					cout << " ,";
				}
			}
			cout << endl;

			cout << "\t\tCity From: ";
			cin >> city_from;

			cout << "\t\tCity To: ";
			cin >> city_to;

			//  ----------------Lahore to any City-----------------------
			if (city_from == "Lahore" || city_from == "lahore" && city_to == "Islamabad" || city_to == "islamabad")
			{
				cout << "\t\tLahore-LHE to Islamabad-ISB" << endl;
				total_time = 55;
				dist = 261;
				departure_time = 1200;
				arrival_time = departure_time + total_time;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.30));
				}

				totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.05));


				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}
			else if (city_from == "Lahore" || city_from == "lahore" && city_to == "Karachi" || city_to == "karachi")
			{
				cout << "\t\tLahore-LHE to Karachi-KHI" << endl;
				total_time = 105;
				dist = 1020;
				departure_time = 0100;
				arrival_time = 0245;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.30));
				}

				totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.05));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}
			else if (city_from == "Lahore" || city_from == "lahore" && city_to == "Quetta" || city_to == "quetta")
			{
				cout << "\t\tLahore-LHE to Quetta-UET" << endl;
				total_time = 80;
				dist = 724;
				departure_time = 0200;
				arrival_time = 0320;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.30));
				}

				totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.05));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}
			else if (city_from == "Lahore" || city_from == "lahore" && city_to == "Peshawer" || city_to == "Peshawer")
			{
				cout << "\t\tLahore-LHE to Peshawer-PSH" << endl;
				total_time = 57;
				dist = 378;
				departure_time = 0300;
				arrival_time = 0357;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.30));
				}

				totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.05));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}




			//  ----------------Islamabad to any City
			else if (city_from == "Islamabad" || city_from == "islamabad" && city_to == "Peshawer" || city_to == "Peshawer")
			{
				cout << "\t\tIslamabad-ISB to Peshawer-PSH" << endl;
				total_time = 39;
				dist = 131;
				departure_time = 1200;
				arrival_time = 1239;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.30));
				}

				totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.05));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}
			else if (city_from == "Islamabad" || city_from == "islamabad" && city_to == "Lahore" || city_to == "lahore")
			{
				cout << "\t\tLahore-LHE to Islamabad-ISB" << endl;
				total_time = 55;
				dist = 261;
				departure_time = 1200;
				arrival_time = departure_time + total_time;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.30));
				}

				totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.05));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}
			else if (city_from == "Islamabad" || city_from == "islamabad" && city_to == "Karachi" || city_to == "karachi")
			{
				cout << "\t\tIslamabad-ISB to Karachi-KHI" << endl;
				total_time = 115;
				dist = 1124;
				departure_time = 1200;
				arrival_time = 0155;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.30));
				}

				totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.05));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}
			else if (city_from == "Islamabad" || city_from == "islamabad" && city_to == "quetta" || city_to == "Quetta")
			{
				cout << "\t\tIslamabad-ISB to Quetta-UET" << endl;
				total_time = 80;
				dist = 688;
				departure_time = 0200;
				arrival_time = 0225;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.30));
				}

				totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.05));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}






			//  ----------------Karachi to any City
			else if (city_from == "Karachi" || city_from == "karachi" && city_to == "quetta" || city_to == "Quetta")
			{
				cout << "\t\tKarachi-KHI to Quetta-UET" << endl;
				total_time = 85;
				dist = 592;
				departure_time = 1200;
				arrival_time = 0125;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.30));
				}

				totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.05));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}
			else if (city_from == "Karachi" || city_from == "karachi" && city_to == "islamabad" || city_to == "Islamabad")
			{
				cout << "\t\tKarachi-KHI to Islamabad-ISB" << endl;
				total_time = 115;
				dist = 1124;
				departure_time = 1200;
				arrival_time = 0155;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.30));
				}

				totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.05));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}
			else if (city_from == "Karachi" || city_from == "karachi" && city_to == "Lahore" || city_to == "lahore")
			{
				cout << "\t\tKarachi-KHI to Lahore-LHE" << endl;
				total_time = 105;
				dist = 1020;
				departure_time = 0100;
				arrival_time = 0245;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.30));
				}

				totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.05));
				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}
			else if (city_from == "Karachi" || city_from == "karachi" && city_to == "Peshawer" || city_to == "peshawer")
			{
				cout << "\t\tKarachi-KHI to Peshawer-PSH" << endl;
				total_time = 110;
				dist = 1092;
				departure_time = 0100;
				arrival_time = 0250;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.30));
				}

				totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.05));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}



			// --------------Quetta to anywhere--------------
			else if (city_from == "Quetta" || city_from == "quetta" && city_to == "Peshawer" || city_to == "peshawer")
			{
				cout << "\t\tQuetta-UET to Peshawer-PSH" << endl;
				total_time = 75;
				dist = 603;
				departure_time = 0500;
				arrival_time = 0615;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.30));
				}

				totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.05));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}
			else if (city_from == "Quetta" || city_from == "quetta" && city_to == "Karachi" || city_to == "karachi")
			{
				cout << "\t\tQuetta-UET to Karachi-KHI" << endl;
				total_time = 85;
				dist = 592;
				departure_time = 300;
				arrival_time = 0425;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.30));
				}

				totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.05));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}
			else if (city_from == "Quetta" || city_from == "quetta" && city_to == "Islamabad" || city_to == "islamabad")
			{
				cout << "\t\tQuetta-UET to Islamabad-ISB" << endl;
				total_time = 80;
				dist = 688;
				departure_time = 0400;
				arrival_time = 0525;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 20000) - ((total_time / 60) * 20000 * 0.30));
				}
				totalprice = (((total_time / 60) * 20000) - ((total_time / 60) * 20000 * 0.05));


				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;
			}
			else if (city_from == "Quetta" || city_from == "quetta" && city_to == "Lahore" || city_to == "lahore")
			{
				cout << "\t\tQuetta-UET to Lahore-LHR" << endl;
				total_time = 80;
				dist = 724;
				departure_time = 0400;
				arrival_time = 0520;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.30));
				}

				totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.05));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}



			//---------------Peshawer to all places
			else if (city_from == "Peshawer" || city_from == "peshawer" && city_to == "Lahore" || city_to == "lahore")
			{
				cout << "\t\tPeshawer-PSH to Lahore-LHR" << endl;
				total_time = 57;
				dist = 378;
				departure_time = 0600;
				arrival_time = 0757;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.30));
				}

				totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.05));


				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}
			else if (city_from == "Peshawer" || city_from == "peshawer" && city_to == "Islamabad" || city_to == "islamabad")
			{
				cout << "\t\tPeshawer-PSH to Islamabad-ISB" << endl;
				total_time = 39;
				dist = 131;
				departure_time = 1200;
				arrival_time = 1239;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.30));
				}

				totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.05));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}
			else if (city_from == "Peshawer" || city_from == "peshawer" && city_to == "Karachi" || city_to == "karachi")
			{
				cout << "\t\tPeshawer-PSH to Karachi-KHI" << endl;
				total_time = 110;
				dist = 1092;
				departure_time = 0600;
				arrival_time = 0750;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.30));
				}

				totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.05));

				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}
			else if (city_from == "Peshawer" || city_from == "peshawer" && city_to == "Quetta" || city_to == "quetta")
			{
				cout << "\t\tPeshawer-PSH to Quetta-UET" << endl;
				total_time = 75;
				dist = 603;
				departure_time = 0600;
				arrival_time = 0715;
				if (cancel == 1)
				{
					totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.30));
				}

				totalprice = (((total_time / 60) * 10000) + ((total_time / 60) * 10000 * 0.05));


				cout << "\t\tTotal Time: " << total_time << " mins." << endl;
				cout << "\t\tTotal Distance: " << dist << " Kms." << endl;
				cout << "\t\tDeparture Time: " << departure_time << " hrs" << endl;
				cout << "\t\tArrival Time: " << arrival_time << " hrs" << endl;

			}


			break;
		}
		default:
		{

			break;

		}


		}




	}
	void payment()
	{
		cout << "\t\tThis flight has a ticket cost of: " << totalprice << " after government tax deduction." << endl;
	}

	friend ostream& operator<<(ostream& out, FlightDetails& flight)           //cost find through overload stream operator
	{
		out << "\t\tTicket Price of the flight: " << flight.totalprice;
		return out;
	}


};
class User
{
private:
	string name;
	string password;
public:
	User()
	{
		name = "";
		password = "";
	}
	User(string n,string p)
	{
		name = n;
		password = p;
	}
	string getname()
	{
		return name;
	}
	string getpassword()
	{
		return password;
	}
	void setname(string n)
	{
		name = n;
	}
	void setpassword(string pass)
	{
		password = pass;
	}
	bool loggedin()
	{
		string un;
		string pass;

		cout << "\t\tEnter Username: " ;
		cin >> un;

		cout << "\t\tEnter Password: ";
		cin >> pass;

		ifstream read("login.txt");
		getline(read, un);
		getline(read, pass);

		if (un == name)
		{
			return true;
		}
		else
		{
			return false;
		}



	}


};

class Admin:public User
{
private:
	string username;
	string password;
public:
	FlightDetails fd;
	Admin()
	{
		username = '\0';
		password = '\0';
	}
	Admin(string u, string p,string username,string password):User(u,p)    //inheritance constructor
	{
		this->username = username;
		this->password = password;
	}
	string getusername()
	{
		return username;
	}
	string getpassword()
	{
		return password;
	}
	void setusername(string u_n)
	{
		username = u_n;
	}
	void setpassword(string pass)
	{
		password = pass;
	}
	void login()
	{
		string user;
		string pass;

	user:               //Incorrect username and password will again start from here
		cout << "\t\tEnter the username: ";
		cin >> user;

		cout << "\t\tEnter the password: ";
		while (true)
		{
			char ch;
			ch = _getch();        //it is used to hold the output screen for some time until the user passes a key from the keyboard to exit the console screen

			if (ch == 13)     //13 represents enter key means if enter key is pressed then follow the steps
			{
				break;
			}
			else if (ch == 8)       //8 represents backspace key means if backspace key is pressed then follow the steps
			{

				pass.pop_back();                   // remove the last character from the password
				cout << "\b \b";                       // move the cursor back, print a space, and move the cursor back again

			}

			else
			{

				pass.push_back(ch);  // add the entered character to the password
				cout << "*";             // print a star character on the console
			}
		}
		cout << endl;
		password = pass;


		if (username == user && password == pass)
		{
			adminregister = true;
			cout << "\t\tLogin Successfull ! " << endl;
		}
		if (username == user && password != pass)
		{
			system("cls");
			cout << "\t\tIncorrect Password..." << endl;
			cout << "\t\tEnter the correct Password!! " << endl;
			goto user;

		}
		if (username != user && password == pass)
		{
			system("cls");
			cout << "\t\tIncorrect Username..." << endl;
			cout << "\t\tEnter the correct Username!! " << endl;
			goto user;
		}
		if (username != user && password != pass)
		{
			system("cls");
			cout << "\t\tIncorrect Username and Password..." << endl;
			cout << "\t\tTry Again!! " << endl;
			goto user;
		}

	}
	void changeflightdetails()
	{
		int totaltime;
		string routedetails;
		int check;
		string contact;

		cout << "\t\tYou can now perform the following functions: " << endl;
		up:
		cout << "\t\tPress 1:Change the total time for the flight. " << endl;
		cout << "\t\tPress 2:Change the routes for the flight. " << endl;
		cout << "\t\tPress 3:Update the inquiry details. " <<endl;
		cout << "\t\tPress 4:Check updated details. ";
		cin >> check;

		switch (check)
		{
		case 1:
		{
			fd.scheduleDetails();     //composition
			cout << "\t\tThese are the previous details of the flight. Now enter new total time for it. " << endl;
			cin >> totaltime;
			cout << "\t\tTotal Time Updated." << endl;
			Sleep(3000);
			break;
			
		}
		case 2:
		{
			fd.scheduleDetails();     //composition
			cout << "\t\tThese are the previous details of the flight. Now enter new route for it. " << endl;
			getline(cin, routedetails);
			cout << "\t\tRoute details Updated." << endl;
			Sleep(3000);
			break;

			break;
		}
		case 3:
		{

			cout << "\t\tEnter new inquiry details. " << endl;
			cout << "\t\tEnter Emergency Number: ";
			cin >> contact;
			cout << "\t\tEmergency Number Updated." << endl;
			Sleep(3000);
			break;

		}
		case 4:
		{
			cout << "The updated total time is: " << totaltime << " and new route is: " << routedetails << " and new emergency contact is: " << contact << endl;
			Sleep(10000);
			break;
		}
		default:
		{

			cout << "Choose the right option." << endl;
			Sleep(3000);
			goto up;
		}



		}
		

	}






};
class Passport
{
private:
	string pass_no;
	string destination;       //local or international
	bool visa;
	bool visastamp;
public:
	Passport()
	{
		pass_no = '\0';
		destination = '\0';
		visa = false;
		visastamp = false;
	}
	Passport(string p_no, string d, bool v, bool v_s)
	{
		pass_no = p_no;
		destination = d;
		visa = v;
		visastamp = v_s;
	}
	string getpassno()
	{
		return pass_no;
	}
	void setpassno(string p)
	{
		pass_no = p;
	}
	string getdestination()
	{
		return destination;
	}
	void setdestination(string d)
	{
		destination = d;
	}
	bool getvisa()
	{
		return visa;
	}
	void setvisa(bool v)
	{
		visa = v;
	}
	bool getvisastamp()
	{
		return visastamp;
	}
	void setvisastamp(bool v)
	{
		visastamp = v;
	}
	void passno()
	{
		cout << "Enter you passport number: " ;
		cin >> pass_no;
	}
	void checkvisa()
	{
		cout << "\t\tPlease tell that you have visa or not?" << endl;
		cout << "\t\tEnter 1 if you have and 2 if you don't have: " ;
		cin >> visa;

	}
	void checkstamp()
	{
		cout << "\t\tPlease tell that your passport has visa stamp? " << endl;
		cout << "\t\tEnter 1 if you have and 2 if you don't have: " ;
		cin >> visastamp;

	}


};
class Pessenger:public User
{
private:
	string cnic;
	string username;
	string password;
	int age;
	string gender;
public:
	Passport P;         //composition
	Booking *b;                   //aggregation
	Pessenger()             
	{
		
		cnic = '\0';
		username = '\0';
		password = '\0';
		age = 0;
		gender = "";
	}
	Pessenger(string u, string pa,string cnic, string username, string password,int a,string g) :User(u, pa)     //inheritance constructor            // //aggregation
	{
		this->cnic = cnic;
		this->username = username;
		this->password = password;
		age = a;
		gender = g;
	}
	Pessenger(Booking* p)         //for Aggregation
	{
		this->b = p;
	}
	string getcnic()
	{
		return cnic;
	}
	void setcnic(string c)
	{
		cnic = c;
	}
	string getusername()
	{
		return username;
	}
	string getpassword()
	{
		return password;
	}
	void setusername(string u_n)
	{
		username = u_n;
	}
	string getgender()
	{
		return gender;
	}
	void setgender(string g)
	{
		gender = g;
	}
	void setpassword(string pass)
	{
		password = pass;
	}
	int getage()
	{
		return age;
	}
	void setage(int a)
	{
		age = a;
	}
	void login()
	{
		string user;
		string pass;

		user:                                   //Incorrect username and password will again start from here
		cout << "\t\tEnter the username: ";
		cin >> user;
		cout << "\t\tEnter the password: ";
		while (true)
		{
			char ch;
			ch = _getch();        //it is used to hold the output screen for some time until the user passes a key from the keyboard to exit the console screen

			if (ch == 13)     //13 represents enter key means if enter key is pressed then follow the steps
			{
				break;
			}
			else if (ch == 8)       //8 represents backspace key means if backspace key is pressed then follow the steps
			{

				pass.pop_back();                   // remove the last character from the password
				cout << "\b \b";                   // move the cursor back, print a space, and move the cursor back again

			}

			else
			{

				pass.push_back(ch);  // add the entered character to the password
				cout << "*";             // print a star character on the console
			}
		}
		cout << endl;
		password = pass;

		ifstream read("login.txt");



		if (username == user && password == pass)
		{
			cout << "\t\tLogin Successfull ! " << endl;
		}
		if (username == user && password != pass)
		{
			system("cls");
			cout << "\t\tIncorrect Password..." << endl;
			cout << "\t\tEnter the correct Password!! " << endl;
			goto user;

		}
		if (username != user && password == pass)
		{
			system("cls");
			cout << "\t\tIncorrect Username..." << endl;
			cout << "\t\tEnter the correct Username!! " << endl;
			goto user;
		}
		if (username != user && password != pass)
		{
			system("cls");
			cout << "\t\tIncorrect Username and Password..." << endl;
			cout << "\t\tTry Again!! " << endl;
			goto user;
		}


	}
	void signup()
	{
		cout << "\t\tEnter the username: ";
		cin >> username;

		pass:
		cout << "\t\tEnter the Password: ";
		while (true)
		{
			char ch;
			ch = _getch();        //it is used to hold the output screen for some time until the user passes a key from the keyboard to exit the console screen

			if (ch == 13)     //13 represents enter key means if enter key is pressed then follow the steps
			{        
				break; 
			}
			else if (ch == 8)       //8 represents backspace key means if backspace key is pressed then follow the steps
			{ 
				
				password.pop_back();                   // remove the last character from the password
				cout << "\b \b";                       // move the cursor back, print a space, and move the cursor back again
				
			}

			else  
			{

				password.push_back(ch);  // add the entered character to the password
				cout << "*";             // print a star character on the console
			}
		}		
		cout << endl;
		this->password = password;

		ofstream file;
		file.open("login.txt");

		file << username << endl;
		file << password << endl;

		file.close();


		try {

			if (verifyPassword(password) == true)      //Checks if Password is valid
			{
			cnic:
				cout << "\t\tEnter your CNIC: " << endl;
				cout << "\t\tYour CNIC should consists of 13 digits: " << endl;
				cin >> cnic;
				if (cnic.length() != 13)               //Check if CNIC is valid
				{
					system("cls");
					cout << "\t\tInvalid CNIC length. Please enter a valid CNIC." << endl;
					goto cnic;
				}
				else
				{
					if (Validcnic(cnic) == true)         // Check if CNIC is not already in use  
					{

						cout << "\t\tCongratulations!!! You have been registered successfully. " << endl;
						register_user = true;
						return;
					}
					else
					{
						system("cls");
						cout << "\t\tThis CNIC is already registered. Please enter a different CNIC." << endl;
						goto cnic;
					}
				}
			}
			else
			{
				system("cls");
				string send_buffer = "\t\tPassword must be at least 8 characters long and contain at least one special character, uppercase letter, lowercase letter, and numeric digit.";
				throw(send_buffer);
			}
		}
		catch (string buffer)
		{
			cout << buffer << endl;
			goto pass;
		}
		
	}
	void basicinformation()
	{
		cout << "\t\tEnter you age: " << endl;
		cin >> age;

		cout << "\t\tEnter your gender(Male OR Female): " << endl;
		cin >> gender;

	}
	bool Validcnic(string c)      // Check if CNIC is not already in use
	{
		if (cnic==c)
		{
			return true;
		}
		else
		{
			
			return false;
		}

	}
	bool verifyPassword(string pass)
	{
		bool uppercase = false;
		bool lowercase = false;
		bool special_char = false;
		bool numeric_digit = false;

		for (int i = 0; i < pass.length(); i++)
		{
			char c;
			c = pass[i];

			if (ispunct(c))          //pre-build funtion that check the special character in the password one by one
			{
				special_char = true;
			}
			else if (isupper(c))            //pre-build funtion that check the uppercase character in the password one by one
			{
				uppercase = true;
			}
			else if (islower(c))            //pre-build funtion that check the lowercase character in the password one by one
			{
				lowercase = true;
			}
			else if (isdigit(c))            //pre-build funtion that check the numeric digits in the password one by one
			{
				numeric_digit = true;
			}

		}
		if (special_char == true && uppercase == true && lowercase == true && numeric_digit == true && pass.length() >= 8)
		{
			return true;
		}
		else
		{
			
			return false;
		}

	}
	void changePassword()
	{
		pass:
		cout << "\t\tPlease Enter your new password: " ;
		cin >> password;
		verifyPassword(password);
		if (verifyPassword(password)==true)
		{
			cout << "\t\tPassword Changed Successfuly!!" << endl;
		}
		else
		{
			cout << "\t\tPassword must be at least 8 characters long and contain at least one special character, uppercase letter, lowercase letter, and numeric digit." << endl;
			goto pass;
		}


	}
	void changeusername()
	{
		cout << "\t\tEnter your new username: " ;
		cin >> username;

		cout << "\t\tUsername Updated!! " << endl;
	}
	void passportcheck()
	{
		cout << "\t\tVerify Your Passport Details. " << endl;
		P.passno();                  //through compostion
		
		int temp;
		cout << "\t\tDo you want to travel Internationally or Local" << endl;
		a:
		cout << "\t\tPress 1 for International and 2 for Local. " << endl;
		cin >> temp;
		if (temp==1)
		{
			cout << "\t\tYou have Foreign Passport" << endl;
			P.checkvisa();
			P.checkstamp();

		}
		else if (temp==2)
		{
			cout << "\t\tYou have Local Passport and you don't need any Visa. " << endl;
		}
		else
		{
			cout << "\t\tEnter correct number." << endl;
			goto a;
		}
		
	}
	void mostVisitedCountry()
	{

		cout << "\t\tThe Most Visited Country is France that have 90 Million Visitors and have the travelling cost of almost $255 per day." << endl;

	}
	



};

class Airport
{
private:
	string city;
	string direction;       //north oor south
	int no_of_planes;
public:
	Airport()
	{
		city = "";
		direction = "";
		no_of_planes = 5;
	}
	Airport(string c,string d,int n_o_p)
	{
		city = c;
		direction = d;
		no_of_planes = n_o_p;
	}
	void details()
	{
		cout << "\t\tEnter the airport details. " << endl;
		cout << "\t\tSelect the direction of the airport.i.e North or South: " ;
		cin >> direction;

		cout << "\t\tThis Airport has: " << no_of_planes << " no of planes. " << endl;

	}

};
class Booking
{
protected:
	int maxSeats;
	int availableSeats;
	int seatbooked;
public:
	FlightDetails fl;          //composition
	Booking()
	{
		//capacity = 0;
		seatbooked = 0;
		maxSeats = 25;
		availableSeats = 0;
	}
	Booking(int m,int s,int sb)
	{
		maxSeats = m;
		availableSeats = s;
		//capacity = c;
		seatbooked = sb;
	}
	void showflightdetails()
	{
		fl.scheduleDetails();          //through composition

	}
	void bookflight()
	{
		cout << "\t\t--------------------------------Book Your Flight--------------------------------" << endl;
		fl.scheduleDetails();
		
		fl.payment();
		cout << "\t\tIf you want to book your seat press 1 and any other number to go back" << endl;
		
		int book;
		cin >> book;

		if (book == 1)
		{

			bookseat();
			cout << fl;              //cost through overload stream operator
			cancelseat();

		}


	}
	
	void bookseat()
	{



		bool temp;
		cout << "\t\tDo you want to book the seat. " << endl;
		cout << "\t\tPress 1 if you want to book seat and 0 if you don't want to. " ;
		cin >> temp;

		if (temp == 1)
		{

			cout << "\t\tEnter the number of seats you want to book." ;
			cin >> seatbooked;

			availableSeats = Total_seats - seatbooked;      //available seats left in the plane
			if (availableSeats < Total_seats)
			{
				
				cout << "\t\tYour seats have been booked successfully. " << endl;
				availableSeats += seatbooked;
				
			}
			else
			{
				cout << "\t\tThere is no capacity in the plane. " << endl;
			}
		}
	}
	void cancelseat()
	{
		bool temp;
		cout << "\t\tDo you want to cancel the seat. " << endl;
		cout << "\t\tPress 1 if you want to cancel seat and 0 if you don't want to. ";
		cin >> temp;

		if (temp == 1)
		{
			seat:
			cout << "\t\tEnter the number of seats you want to cancel.";
			cin >> seatbooked;
			
				cout << "\t\tSeats have been canceled. " << endl;
				availableSeats -= seatbooked;
				cancel == 1;
				

				
			
			
		}
	}



};





void verifyFinancialDetail()
{
	detail:
	cout << "\t\tEnter you Financial Details: " << endl;

	string accountNumber;
	string routingNumber;

	cout << "\t\tEnter your account number: ";
	cin >> accountNumber;

	cout << "\t\tEnter your routing number: ";
	cin >> routingNumber;

	if (accountNumber.length()==0 || routingNumber.length() == 0)
	{
		cout << "\t\tInvalid account details. Please try again." << endl;
		goto detail;
	}
	else 
	{
		cout << "\t\tAccount details verified successfully!" << endl;
	}
}

void menu()
{
	int choice;          //use to check that you want to login or signup
	Admin a[10];
	Pessenger p[100];

	a[0].setusername("Azghan");           //few admins already have login details in the code
	a[0].setpassword("12345");
	a[1].setusername("Ahmad");
	a[1].setpassword("12345");
	a[2].setusername("Amna");
	a[2].setpassword("12345");
	a[3].setusername("Munir");
	a[3].setpassword("12345");
	a[4].setusername("Asad");
	a[4].setpassword("12345");
	a[5].setusername("Zubair");
	a[5].setpassword("12345");
	a[6].setusername("azghan");
	a[6].setpassword("12345");
	a[7].setusername("Sahir");
	a[7].setpassword("12345");
	a[8].setusername("Hassan");
	a[8].setpassword("12345");
	a[9].setusername("Talha");
	a[9].setpassword("12345");


	while (true)
	{

		cout << "\t\tEnter any choice from the given options: " << endl;


		cout << "\t\tPress 1 for Signup " << endl;
		cout << "\t\tPress 2 for Login " << endl;                          
		cout << "\t\tPress 3 for Basic Information " << endl;
		cout << "\t\tPress 4 for Exit " << endl;

		cin >> choice;

		system("cls");



		switch (choice)
		{
		case 1:
		{
			cout << "\t\t--------------------------------Sign Up to your Account--------------------------------" << endl;
			p[0].signup();
			cout << "\t\tPLease wait a moment...." << endl;
			Sleep(4000);
			break;
		}
		case 2:
		{

			cout << "\t\t--------------------------------Login to your Account--------------------------------" << endl;

			int check;
			cout << "\t\tYou want to login as admin or user? " << endl;
			cout << "\t\tPress 1- Login as Admin. " << endl;
			cout << "\t\tPress 2- Login as User. " << endl;
			cout << "\t\tPress 3- Main Menu. " ;
			cin >> check;
			if (check == 1)
			{
				system("cls");
				a[0].login();
				if (adminregister == true)
				{

					a[0].changeflightdetails();
				}
				else
				{
					break;
				}

			}
			else if (check ==2)
			{
				system("cls");
				p[0].login();      //user login

				if (register_user = true)
				{
					
					cout << "\t\tNow you are in your Account!!" << endl;

					verifyFinancialDetail();
					p[0].basicinformation();
					p[0].passportcheck();

					int check;
					up:
					cout << "\t\tEnter your choice: " << endl;
					cout << "\t\tPress 1: Schedule of FLights. " << endl;
					cout << "\t\tPress 2: Book the FLight. " << endl;
					cout << "\t\tPress 3: Change Account Information. " ;
					cin >> check;

					switch (check)
					{
					case 1:
					{
						FlightDetails f;
						f.scheduleDetails();


						Sleep(1000);
						goto up;

						break;

					}
					case 2:
					{

						Booking b;
						Pessenger* p = new Pessenger(&b);      //aggregation

						b.bookflight();

						delete p;


						Sleep(1000);
						goto up;
						

						break;
					}
					case 3:
					{
						int press;
						cout << "\t\tWhat do you want to change in your account information. " << endl;
						pres:
						cout << "\t\tPress 1- Change Username. " << endl;
						cout << "\t\tPress 2- Change Password." << endl;
						cout << "\t\tPress 3- Go Back. ";
						cin >> press;

						if (press == 1)
						{
							p[0].changeusername();
						}
						else if (press == 2)
						{
							p[0].changePassword();
						}
						else if (press == 3)
						{
							break;
						}
						else
						{
							cout << "\t\tEnter correct choice." << endl;
							Sleep(3000);
							goto pres;
						}
						

						break;
					}


						
					default:
					{
						cout << "\t\tEnter Correct Choice." << endl;
						Sleep(1000);
						goto up;
						

						break;

					}

					}


				}
				
				

				

			}
				

			break;
		}
		case 3:
		{
			int check;
			
			cout << "\t\t--------------------------------Basic Information Panel--------------------------------" << endl;
		start:
			cout << "\t\tPress 1- Flight Details " << endl;
			cout << "\t\tPress 2- Most Visited Country " << endl;
			cout << "\t\tPress 3- Airport Details ";


			cin >> check;

			switch (check)
			{
			case 1:
			{
				FlightDetails fd;
				fd.scheduleDetails();

				break;
			}
			case 2:
			{
				Pessenger pp;
				pp.mostVisitedCountry();
				Sleep(1000);
				break;
			}
			case 3:
			{
				Airport a;
				a.details();
				
				Sleep(1000);
				break;
			}
			default:
			{
				cout << "\t\tEnter Correct Choice." << endl;
				Sleep(1000);
				goto start;
				break;
			}
			}

			break;
		}
		case 4:
		{
			cout << "\t\tThank You for visiting our Website." << endl;

			Sleep(10000);

			exit(0);

		}
		default:
		{
			cout << "\t\tPlease enter the correct choice..." << endl;

			Sleep(1000);
			break;
		}
			
		}
		system("cls");
	}


}



int main()
{

	system("COLOR 3f");
	cout << "\n\n\n\n";
	cout << "\t\t--------------------------------------------------------------------------------" << endl;
	cout << "\t\t--------------------NUCES Airline Flight System (NAFS)--------------------------" << endl;


	menu();


	return 0;
}