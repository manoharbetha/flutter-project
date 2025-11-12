import 'package:flutter/material.dart';

void main() {
  runApp(WellnessHubApp());
}

class WellnessHubApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Wellness Hub',
      theme: ThemeData.dark().copyWith(
        primaryColor: Color(0xFF6C63FF),
        scaffoldBackgroundColor: Color(0xFF1A1A2E),
        cardColor: Color(0xFF16213E),
        colorScheme: ColorScheme.dark(
          primary: Color(0xFF6C63FF),
          secondary: Color(0xFF00D9FF),
        ),
      ),
      home: WellnessHomePage(),
      debugShowCheckedModeBanner: false,
    );
  }
}

class WellnessHomePage extends StatefulWidget {
  @override
  _WellnessHomePageState createState() => _WellnessHomePageState();
}

class _WellnessHomePageState extends State<WellnessHomePage> {
  int waterIntake = 0;
  int waterGoal = 8;
  int steps = 0;
  int stepsGoal = 10000;
  List<String> meals = [];
  int meditationSeconds = 0;
  bool isMeditating = false;
  int currentMood = 3;
  List<int> weeklyMoods = [3, 4, 3, 5, 4, 3, 4];
  
  final List<String> motivationalQuotes = [
    "Every day is a fresh start! 🌅",
    "Small steps lead to big changes 💪",
    "You are stronger than you think 🦋",
    "Progress, not perfection ⭐",
    "Believe in yourself 🌟",
    "Your health is an investment 💎",
  ];

  int get healthScore {
    double waterScore = (waterIntake / waterGoal * 25).clamp(0, 25);
    double stepsScore = (steps / stepsGoal * 25).clamp(0, 25);
    double mealsScore = (meals.length / 3 * 20).clamp(0, 20);
    double meditationScore = (meditationSeconds / 600 * 15).clamp(0, 15);
    double moodScore = (currentMood / 5 * 15);
    
    return (waterScore + stepsScore + mealsScore + meditationScore + moodScore).round();
  }

  Color get scoreColor {
    if (healthScore >= 80) return Colors.green;
    if (healthScore >= 60) return Colors.orange;
    return Colors.red;
  }

  void startMeditation() {
    setState(() {
      isMeditating = true;
    });
    
    Future.delayed(Duration(seconds: 1), () {
      if (isMeditating && mounted) {
        setState(() {
          meditationSeconds++;
        });
        startMeditation();
      }
    });
  }

  void stopMeditation() {
    setState(() {
      isMeditating = false;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Wellness Hub', style: TextStyle(fontWeight: FontWeight.bold)),
        backgroundColor: Color(0xFF16213E),
        elevation: 0,
      ),
      body: SingleChildScrollView(
        child: Padding(
          padding: EdgeInsets.all(16),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              // Health Score Card
              Container(
                width: double.infinity,
                padding: EdgeInsets.all(20),
                decoration: BoxDecoration(
                  gradient: LinearGradient(
                    colors: [Color(0xFF6C63FF), Color(0xFF00D9FF)],
                    begin: Alignment.topLeft,
                    end: Alignment.bottomRight,
                  ),
                  borderRadius: BorderRadius.circular(20),
                ),
                child: Column(
                  children: [
                    Text('Daily Health Score', style: TextStyle(fontSize: 18)),
                    SizedBox(height: 10),
                    Text(
                      '$healthScore',
                      style: TextStyle(fontSize: 60, fontWeight: FontWeight.bold),
                    ),
                    Text('out of 100', style: TextStyle(fontSize: 14)),
                    SizedBox(height: 15),
                    Text(
                      motivationalQuotes[DateTime.now().day % motivationalQuotes.length],
                      style: TextStyle(fontSize: 16, fontStyle: FontStyle.italic),
                      textAlign: TextAlign.center,
                    ),
                  ],
                ),
              ),
              
              SizedBox(height: 20),
              
              // Water Intake Tracker
              _buildCard(
                icon: Icons.water_drop,
                title: 'Water Intake',
                color: Colors.blue,
                child: Column(
                  children: [
                    Row(
                      mainAxisAlignment: MainAxisAlignment.center,
                      children: [
                        Text('$waterIntake / $waterGoal glasses', style: TextStyle(fontSize: 20)),
                      ],
                    ),
                    SizedBox(height: 10),
                    LinearProgressIndicator(
                      value: (waterIntake / waterGoal).clamp(0.0, 1.0),
                      backgroundColor: Colors.grey[800],
                      color: Colors.blue,
                      minHeight: 10,
                    ),
                    SizedBox(height: 15),
                    Row(
                      mainAxisAlignment: MainAxisAlignment.center,
                      children: [
                        ElevatedButton.icon(
                          onPressed: () {
                            setState(() {
                              if (waterIntake > 0) waterIntake--;
                            });
                          },
                          icon: Icon(Icons.remove),
                          label: Text(''),
                          style: ElevatedButton.styleFrom(
                            backgroundColor: Colors.red[700],
                          ),
                        ),
                        SizedBox(width: 20),
                        ElevatedButton.icon(
                          onPressed: () {
                            setState(() {
                              waterIntake++;
                            });
                          },
                          icon: Icon(Icons.add),
                          label: Text('Add Glass'),
                          style: ElevatedButton.styleFrom(
                            backgroundColor: Colors.blue[700],
                          ),
                        ),
                      ],
                    ),
                  ],
                ),
              ),
              
              SizedBox(height: 15),
              
              // Steps Tracker
              _buildCard(
                icon: Icons.directions_walk,
                title: 'Daily Steps',
                color: Colors.green,
                child: Column(
                  children: [
                    Text('$steps / $stepsGoal steps', style: TextStyle(fontSize: 20)),
                    SizedBox(height: 10),
                    LinearProgressIndicator(
                      value: (steps / stepsGoal).clamp(0.0, 1.0),
                      backgroundColor: Colors.grey[800],
                      color: Colors.green,
                      minHeight: 10,
                    ),
                    SizedBox(height: 15),
                    Row(
                      mainAxisAlignment: MainAxisAlignment.center,
                      children: [
                        ElevatedButton(
                          onPressed: () {
                            setState(() {
                              steps += 100;
                            });
                          },
                          child: Text('+100'),
                          style: ElevatedButton.styleFrom(
                            backgroundColor: Colors.green[700],
                          ),
                        ),
                        SizedBox(width: 10),
                        ElevatedButton(
                          onPressed: () {
                            setState(() {
                              steps += 500;
                            });
                          },
                          child: Text('+500'),
                          style: ElevatedButton.styleFrom(
                            backgroundColor: Colors.green[700],
                          ),
                        ),
                        SizedBox(width: 10),
                        ElevatedButton(
                          onPressed: () {
                            setState(() {
                              steps += 1000;
                            });
                          },
                          child: Text('+1000'),
                          style: ElevatedButton.styleFrom(
                            backgroundColor: Colors.green[700],
                          ),
                        ),
                      ],
                    ),
                  ],
                ),
              ),
              
              SizedBox(height: 15),
              
              // Meal Log
              _buildCard(
                icon: Icons.restaurant,
                title: 'Meal Log',
                color: Colors.orange,
                child: Column(
                  children: [
                    Text('${meals.length} meals logged today', style: TextStyle(fontSize: 18)),
                    SizedBox(height: 10),
                    ...meals.map((meal) => Padding(
                      padding: EdgeInsets.symmetric(vertical: 5),
                      child: Row(
                        children: [
                          Icon(Icons.check_circle, color: Colors.green, size: 20),
                          SizedBox(width: 10),
                          Expanded(child: Text(meal)),
                          IconButton(
                            icon: Icon(Icons.delete, color: Colors.red, size: 20),
                            onPressed: () {
                              setState(() {
                                meals.remove(meal);
                              });
                            },
                          ),
                        ],
                      ),
                    )).toList(),
                    SizedBox(height: 10),
                    ElevatedButton.icon(
                      onPressed: () {
                        showDialog(
                          context: context,
                          builder: (context) {
                            String mealName = '';
                            return AlertDialog(
                              title: Text('Add Meal'),
                              content: TextField(
                                onChanged: (value) => mealName = value,
                                decoration: InputDecoration(hintText: 'e.g., Breakfast - Oatmeal'),
                              ),
                              actions: [
                                TextButton(
                                  onPressed: () => Navigator.pop(context),
                                  child: Text('Cancel'),
                                ),
                                TextButton(
                                  onPressed: () {
                                    if (mealName.isNotEmpty) {
                                      setState(() {
                                        meals.add(mealName);
                                      });
                                      Navigator.pop(context);
                                    }
                                  },
                                  child: Text('Add'),
                                ),
                              ],
                            );
                          },
                        );
                      },
                      icon: Icon(Icons.add),
                      label: Text('Log Meal'),
                      style: ElevatedButton.styleFrom(
                        backgroundColor: Colors.orange[700],
                      ),
                    ),
                  ],
                ),
              ),
              
              SizedBox(height: 15),
              
              // Meditation Timer
              _buildCard(
                icon: Icons.self_improvement,
                title: 'Meditation Timer',
                color: Colors.purple,
                child: Column(
                  children: [
                    Text(
                      '${meditationSeconds ~/ 60}:${(meditationSeconds % 60).toString().padLeft(2, '0')}',
                      style: TextStyle(fontSize: 48, fontWeight: FontWeight.bold),
                    ),
                    SizedBox(height: 15),
                    ElevatedButton.icon(
                      onPressed: isMeditating ? stopMeditation : startMeditation,
                      icon: Icon(isMeditating ? Icons.pause : Icons.play_arrow),
                      label: Text(isMeditating ? 'Pause' : 'Start'),
                      style: ElevatedButton.styleFrom(
                        backgroundColor: isMeditating ? Colors.red[700] : Colors.purple[700],
                        padding: EdgeInsets.symmetric(horizontal: 30, vertical: 15),
                      ),
                    ),
                    if (meditationSeconds > 0)
                      Padding(
                        padding: EdgeInsets.only(top: 10),
                        child: TextButton(
                          onPressed: () {
                            setState(() {
                              meditationSeconds = 0;
                              isMeditating = false;
                            });
                          },
                          child: Text('Reset'),
                        ),
                      ),
                  ],
                ),
              ),
              
              SizedBox(height: 15),
              
              // Mood Tracker
              _buildCard(
                icon: Icons.mood,
                title: 'How are you feeling?',
                color: Colors.pink,
                child: Column(
                  children: [
                    Row(
                      mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                      children: [
                        _buildMoodButton('😢', 1),
                        _buildMoodButton('😕', 2),
                        _buildMoodButton('😐', 3),
                        _buildMoodButton('😊', 4),
                        _buildMoodButton('😄', 5),
                      ],
                    ),
                    SizedBox(height: 15),
                    Text(
                      'This week\'s mood average: ${(weeklyMoods.reduce((a, b) => a + b) / weeklyMoods.length).toStringAsFixed(1)}/5',
                      style: TextStyle(fontSize: 16),
                    ),
                  ],
                ),
              ),
              
              SizedBox(height: 30),
            ],
          ),
        ),
      ),
    );
  }

  Widget _buildCard({required IconData icon, required String title, required Color color, required Widget child}) {
    return Container(
      padding: EdgeInsets.all(20),
      decoration: BoxDecoration(
        color: Color(0xFF16213E),
        borderRadius: BorderRadius.circular(15),
        border: Border.all(color: color.withOpacity(0.3), width: 1),
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Row(
            children: [
              Icon(icon, color: color, size: 28),
              SizedBox(width: 10),
              Text(
                title,
                style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold),
              ),
            ],
          ),
          SizedBox(height: 15),
          child,
        ],
      ),
    );
  }

  Widget _buildMoodButton(String emoji, int value) {
    bool isSelected = currentMood == value;
    return GestureDetector(
      onTap: () {
        setState(() {
          currentMood = value;
          weeklyMoods[DateTime.now().weekday - 1] = value;
        });
      },
      child: Container(
        padding: EdgeInsets.all(12),
        decoration: BoxDecoration(
          color: isSelected ? Colors.pink[700] : Colors.grey[800],
          borderRadius: BorderRadius.circular(12),
          border: Border.all(
            color: isSelected ? Colors.pink : Colors.transparent,
            width: 2,
          ),
        ),
        child: Text(
          emoji,
          style: TextStyle(fontSize: 32),
        ),
      ),
    );
  }
}
