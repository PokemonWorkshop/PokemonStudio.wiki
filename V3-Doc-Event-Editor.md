# Event Editor

The **Event Editor** is a central component of Pokémon Studio to manage the event commands.
It allows game creators to manage the event commands.

## 1. Overview & behavior

The Event Editor use the library [xyflow](https://xyflow.com) (= reactflow).
This allows commands to be presented in graph form. There are three fundamental entities:
* Command: it's a node
* Link between commands: in xyflow is named **edge**
* Handle: it is the anchor point that can be placed on a node

File: `src\poc\eventEditor\EventEditor.tsx`

Users can:
* **Drag & drop a command** from the **Command Library** to add a command in the event
* **Delete a command** using DEL key
* **Move a command**
* **Edit a command**
* **Connect a command**

**Multiple selection** is available for **deleting** and **moving commands**.

> [!NOTE]  
> The current visual style is temporary. It will be updated later to better match the overall Pokémon Studio design.

## 2. Code structure and organization

### Adding a **command node**

Folder: `src\poc\nodeEditor`

* Create a command node component (ex: InsertScriptNode)
* Follow this template for the implementation:

```typescript
import { useTranslation } from 'react-i18next';
import { CONTROL, useKeyPress } from '@hooks/useKeyPress';
import { useEventContext } from '@components/event/EventContext';
import { Handle, Position } from '@xyflow/react';
import { EventNodeProps } from './EventNodeProps';
import styled from 'styled-components';
import React, { useMemo } from 'react';

const NewCommandContainer = styled.div``

export const NewCommandNode = ({ id, data: { dialogsRef, command }, selected }: EventNodeProps) => {
  const { setCurrentEditedNode } = useEventContext();
  const { t } = useTranslation();
  const isControlPressed = useKeyPress(CONTROL);
  const commandType = command.type;

  return (
    <>
      {/*Here you can define the handle*/}
      <Handle type="target" position={Position.Left} id="Tleft" />
      <Handle type="source" position={Position.Right} id="Sright" />
      <NewCommandContainer
        onClick={() => {
          if (isControlPressed) return;

          setCurrentEditedNode(id);
          dialogsRef?.current?.openDialog(commandType);
        }}
        data-selected={selected}
      >
        {/*Here is the content of the node*/}
        {t(`event_command_${commandType}`)}
      </BasicNodeContainer>
    </>
  );
};
```

### Adding default values for a command

File: `src\utils\eventCommandCreation.ts`

* Create a function to define default values

Example for the insert script command:
```typescript
const insertScriptCommand = { comment: '', script: '' };

export const EventCommandCreation: Record<StudioEventCommandType, Omit<StudioEventCommand, 'type' | 'connections' | 'studioData'>> = {
  show_message: {},
  ...,
  insert_script: insertScriptCommand, /*Command add here*/
};
```

### Adding a **command editor**

Folder: `src\poc\nodeEditor`

* Create a command editor component (ex: InsertScriptEditor)
* Follow this template for the implementation:

```typescript
const NEW_COMMAND_EDITOR_SCHEMA = EVENT_COMMAND_NEW_COMMAND_VALIDATOR.pick({ /*Select the useful properties*/ });

export const NewCommandEditor = forwardRef<EditorHandlingClose, EventEditorProps>(({ commandId: defaultCommandId, event }, ref) => {
  const { commandId, command } = useCommandEditor(event, defaultCommandId);
  const updateEvent = useUpdateEvent(event);
  const { canClose, getFormData, defaults, formRef } = useZodForm(NEW_COMMAND_EDITOR_SCHEMA, command);
  const { Input } = useInputAttrsWithLabel(NEW_COMMAND_EDITOR_SCHEMA, defaults);
  const { t } = useTranslation();

  const onClose = () => {
    const result = canClose() && getFormData();
    if (!result || !result.success) return;

    const commandsEdited = cloneEntity(event.commands);
    commandsEdited[commandId] = { ...commandsEdited[commandId], ...result.data } as StudioEventNewCommandScript;
    updateEvent({ commands: commandsEdited });
  };
  useEditorHandlingClose(ref, onClose, canClose);

  return (
    <Editor type="edit" title={t(`event_command_new_command`)}>
      <InputFormContainer ref={formRef}>
        <Input name="" label={t(`event_command_label`)} />
      </InputFormContainer>
    </Editor>
  );
});

NewCommandEditor.displayName = 'NewCommandEditor';

```

### Link the command with the command editor

File: `src\poc\nodeEditor\EventEditorOverlay.tsx`

* Add the command editor in the switch case

Example for the insert script command:
```typescript
export const EventEditorOverlay = defineEditorOverlay<EventEditorAndDeletionKeys, { commandId?: CommandId; event: StudioEvent }>(
  'eventEditorOverlay',
  (dialogToShow, handleCloseRef, closeDialog, { commandId, event }) => {
    switch (dialogToShow) {
      case 'show_message':
        ...
      case 'insert_script':
        /* Editor add here */
        return <InsertScriptEditor commandId={commandId} event={event} ref={handleCloseRef} />; 
      ...
    }
  }
);
```

