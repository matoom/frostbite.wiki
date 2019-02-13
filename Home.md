QString KeyboardFilter::toString(Qt::KeyboardModifiers modifiers) {
    QList<QString> activeModifiers;
    QMetaEnum m = QMetaEnum::fromType<Qt::KeyboardModifiers>();
    for(int i; i < m.keyCount(); i++) {

        if(modifiers.testFlag(Qt::KeyboardModifier(m.value(i))))
            activeModifiers << m.key(i);
    }

    return "(" + activeModifiers.join("|") + ")";
}


        commandLine->echoText(QString::number(count++) +" Modifier: " + toString(keyEvent->modifiers()) +
                              "; KeySequence: " + QKeySequence(keyEvent->modifiers()).toString() +
                              "; Key: " + QKeySequence(keyEvent->modifiers() | keyEvent->key()).toString()  +
                              "; Code: " + QString::number(keyEvent->key()));

