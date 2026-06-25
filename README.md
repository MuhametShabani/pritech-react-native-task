# pritech-react-native-task
Buy milk and bread
import React, { useState } from "react";
import {
  View,
  Text,
  FlatList,
  TouchableOpacity
} from "react-native";

export default function TaskListScreen({ navigation }) {
  const [tasks, setTasks] = useState([]);

  return (
    <View style={{ flex: 1, padding: 20 }}>
      <TouchableOpacity
        onPress={() =>
          navigation.navigate("AddTask")
        }
      >
        <Text>Add Task</Text>
      </TouchableOpacity>

      <FlatList
        data={tasks}
        keyExtractor={(item) => item.id}
        renderItem={({ item }) => (
          <Text>{item.title}</Text>
        )}
      />
    </View>
  );
}

import React, { useState } from "react";
import {
  View,
  Text,
  FlatList,
  TouchableOpacity
} from "react-native";

export default function TaskListScreen({ navigation }) {
  const [tasks, setTasks] = useState([]);

  return (
    <View style={{ flex: 1, padding: 20 }}>
      <TouchableOpacity
        onPress={() =>
          navigation.navigate("AddTask")
        }
      >
        <Text>Add Task</Text>
      </TouchableOpacity>

      <FlatList
        data={tasks}
        keyExtractor={(item) => item.id}
        renderItem={({ item }) => (
          <Text>{item.title}</Text>
        )}
      />
    </View>
  );
}

