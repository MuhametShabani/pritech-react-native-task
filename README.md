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
  TextInput,
  Button,
  Alert
} from "react-native";

export default function AddTaskScreen() {
  const [title, setTitle] = useState("");
  const [description, setDescription] =
    useState("");

  const saveTask = () => {
    if (!title.trim()) {
      Alert.alert("Title is required");
      return;
    }

    if (!description.trim()) {
      Alert.alert("Description is required");
      return;
    }

    console.log("Save task");
  };

  return (
    <View style={{ padding: 20 }}>
      <TextInput
        placeholder="Title"
        value={title}
        onChangeText={setTitle}
      />

      <TextInput
        placeholder="Description"
        value={description}
        onChangeText={setDescription}
      />

      <Button
        title="Save"
        onPress={saveTask}
      />
    </View>
  );
}

const toggleTask = (id) => {
  setTasks(
    tasks.map((task) =>
      task.id === id
        ? {
            ...task,
            completed: !task.completed,
          }
        : task
    )
  );
};

<Text>
  {item.completed ? "✅" : "⬜"}
  {item.title}
</Text>

const deleteTask = (id) => {
  setTasks(
    tasks.filter(
      (task) => task.id !== id
    )
  );
};


<Button
  title="Delete"
  onPress={() =>
    deleteTask(item.id)
  }
/>

navigation.navigate(
  "TaskDetails",
  { task: item }
);


export default function TaskDetails({
  route,
}) {
  const { task } = route.params;

  return (
    <View>
      <Text>{task.title}</Text>
      <Text>{task.description}</Text>
      <Text>
        {task.completed
          ? "Completed"
          : "Pending"}
      </Text>
    </View>
  );
}


