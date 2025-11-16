#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

int main() {
    int numCandidates;
    cout << "Enter the number of candidates: ";
    cin >> numCandidates;

    // Dynamically allocate arrays
    string* names = new string[numCandidates];
    int* votes = new int[numCandidates];

    int totalVotes = 0;

    // Input candidate names and votes
    for (int i = 0; i < numCandidates; ++i) {
        cout << "Enter name of candidate #" << (i + 1) << ": ";
        cin >> names[i];
        cout << "Enter votes received by " << names[i] << ": ";
        cin >> votes[i];
        totalVotes += votes[i];
    }

    // Display results
    cout << "\nElection Results:\n";
    cout << left << setw(15) << "Candidate" << setw(15) << "Votes Received" << "% of Total Votes\n";
    cout << fixed << setprecision(2);

    int winnerIndex = 0;
    for (int i = 0; i < numCandidates; ++i) {
        double percent = (static_cast<double>(votes[i]) / totalVotes) * 100;
        cout << left << setw(15) << names[i] << setw(15) << votes[i] << percent << endl;
        if (votes[i] > votes[winnerIndex]) {
            winnerIndex = i;
        }
    }

    cout << "\nTotal Votes: " << totalVotes << endl;
